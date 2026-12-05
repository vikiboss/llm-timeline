---
name: llm-timeline-model-sync
description: Fetch and update the LLM release timeline dataset (src/data/models.json). Default = only new releases from companies already in the dataset; full coverage audits / new vendors require an explicit request. Use when asked to "update the timeline", "add the latest models", or fill gaps in company/mainline coverage.
---

# LLM Timeline 模型同步

核心原则：**机器给候选，人去判断**——API 只用于确定「日期」和「是否有这个模型」，
重要级别、输入模态、中文备注由人根据事实判断，不靠猜。

> **默认口径（最重要）**：用户说「更新模型 / 同步时间线 / 加最新模型」时，默认只做：
> 1. 数据集中**已有公司**的发布；
> 2. `lastUpdated` **之后**的真新发布；
> 3. diff 通常 1~5 条，目标是 < 2 分钟完成。
>
> **不要**默认新增厂商、不要补历史锚点、不要跑全量覆盖审计。
> 用户明确说「补覆盖 / 查缺口 / 全量审计 / 新增厂商 / 从更早开始」才进入文末的**扩展模式**。

## 数据源

| 来源 | 用途 | 可靠性 |
|---|---|---|
| `https://models.dev/api.json` | 全量候选 + `release_date`（100% 填充） | 高（日期权威） |
| 同上，条目里的 `canonical_model_id`（如 `alibaba/qwen4-max`） | 判定模型归属哪家 | 最高（归属权威） |
| 厂商官方 blog / 模型卡 | 确认「首发日」而非「收录日」 | 最高 |

约 330 provider / 9,900 模型。**不要**爬官网，**不要**用搜索摘要当日期来源。

> 全流程只用**一个**快照 `/tmp/models-dev.json`，所有脚本从这里读，别再复制第二份。
> 日期窗口一律从数据集现读 `lastUpdated`，**脚本里不要写死上界**（会随同步过期）。

---

# 快速路径（默认）

## 1. 拉取快照

```bash
cd <项目根目录>
for i in 1 2 3; do
  curl -s --noproxy '*' --max-time 30 -o /tmp/models-dev.json https://models.dev/api.json && [ -s /tmp/models-dev.json ] && break
  echo "fetch attempt $i failed" >&2
  sleep 2
done
node -e 'const d=require("/tmp/models-dev.json");console.log("providers",Object.keys(d).length,"models",Object.values(d).reduce((n,p)=>n+Object.keys(p.models||{}).length,0))'
```

`--noproxy '*'` **必须加**（本机有 HTTP 代理变量，不加会挂住）。失败重试 2 次即放弃。

## 2. 一条命令列候选（已有公司 + 上界之外）

**先看 `dt > lastUpdated` 的真新发布**；按 `canonical_model_id` 归并，
并只保留归属为本地已有公司的条目。第一方漏收的模型会被转售平台的 canonical 前缀捞回来。

```bash
node -e '
const d=require("/tmp/models-dev.json");
const ds=require("./src/data/models.json");
const last=ds.lastUpdated;
const exist=new Set(ds.models.map(m=>m.company));
const CANON={
  "openai/":"openai","anthropic/":"anthropic","google/":"google","xai/":"xai",
  "deepseek/":"deepseek","moonshotai/":"moonshot","zhipuai/":"zhipu","zai/":"zhipu",
  "xiaomi/":"xiaomi","alibaba/":"alibaba","minimax/":"minimax","meta/":"meta",
  "stepfun/":"stepfun","mistral/":"mistral","nvidia/":"nvidia","tencent/":"tencent",
  "bytedance/":"bytedance","baidu/":"baidu","inclusionai/":"inclusionai",
  "meituan/":"meituan","huawei/":"huawei","inception/":"inception","typesafe/":"typesafe"
};
const FIRST={openai:["openai"],anthropic:["anthropic"],google:["google"],xai:["xai"],
  deepseek:["deepseek"],moonshot:["moonshotai"],zhipu:["zhipuai","zai"],xiaomi:["xiaomi"],
  alibaba:["alibaba","alibaba-cn"],minimax:["minimax","minimax-cn"],meta:["meta"],
  stepfun:["stepfun","stepfun-ai"],mistral:["mistral"],nvidia:["nvidia"],
  tencent:["tencent-tokenhub"],bytedance:["bytedance"],baidu:["baidu"]};
const norm=s=>s.toLowerCase().replace(/[^a-z0-9]/g,"");
const known=new Set(ds.models.map(m=>norm(m.name)));
const g=new Map();
for(const pid of Object.keys(d)) for(const m of Object.values(d[pid].models||{})){
  const dt=m.release_date||"";
  if(!dt||dt<=last||dt.startsWith("1970")) continue;
  const cid=m.canonical_model_id||"";
  if(!cid||known.has(norm(m.name||""))) continue;
  const e=Object.entries(CANON).find(([p])=>cid.startsWith(p));
  if(!e||!exist.has(e[1])) continue;
  (g.get(cid)??g.set(cid,[]).get(cid)).push({dt,name:m.name,pid,company:e[1]});
}
console.log("lastUpdated",last,"| 候选",g.size);
[...g.entries()]
  .map(([cid,v])=>[v.map(x=>x.dt).sort()[0],v[0].company,v.length,cid,v[0].name,
    v.some(x=>(FIRST[v[0].company]||[]).includes(x.pid))?"第一方":"转售"])
  .sort((a,b)=>a[0].localeCompare(b[0]))
  .forEach(r=>console.log(r[0],"|",r[1].padEnd(11),"|",String(r[2]).padStart(2)+"家","|",r[5],"|",r[4],"|",r[3]));
'
```

输出就是待判断清单，**通常 0~5 条**。空输出 = 已追上快照，是正常结果，不要硬凑。

**默认跳过**下面这段「回溯窗口」；只有用户说「补漏 / 回溯 / 查收录延迟」才跑：

```bash
node -e '
const d=require("/tmp/models-dev.json"), last=require("./src/data/models.json").lastUpdated;
const SINCE=new Date(Date.parse(last)-7*864e5).toISOString().slice(0,10);
const g=new Map();
for(const pid of Object.keys(d)) for(const m of Object.values(d[pid].models||{})){
  const dt=m.release_date||"";
  if(dt<SINCE||dt>last||dt.startsWith("1970")) continue;
  const cid=m.canonical_model_id||m.id||m.name;
  (g.get(cid)??g.set(cid,[]).get(cid)).push({dt,name:m.name,pid});
}
console.log("window",SINCE,"->",last,"| groups",g.size);
[...g.entries()].map(([k,v])=>[v.map(x=>x.dt).sort()[0],v[0].name,v.length,k])
  .sort((a,b)=>a[0].localeCompare(b[0]))
  .forEach(r=>console.log(r[0],"|",r[1],"|",r[2]+"家","|",r[3]));
'
```

## 3. 先查重（必做，1 行）

动手前查库，候选里常有已收模型；`has` 去重会静默吞掉重复项：

```bash
node -e '
const m=require("./src/data/models.json").models;
["step-5","minimax-m4","qwen-4-35b-a3b"].forEach(id=>console.log(id,JSON.stringify(m.find(x=>x.id===id)||"NOT FOUND")));'
```

`NOT FOUND` 才写入；命中就核对字段，别当新条目再加。

## 4. 人工判断（只判上面这几条）

- **`level`**：`flagship`（首页大图级主力）/ `major`（重要迭代）/ `minor`（`-mini/-flash/-lite`/小尺寸 MoE 等变体）/ `spinoff`（衍生 OSS 微调）。同月多个只有一个 flagship，其余降级。
- **`inputs`**：只能用 `text`/`image`/`audio`/`video`/`pdf`，**不要新增值**（否则 UI 空图标）。视频写 `video`，不要 `file`/`document`。
- **`note`**：只写有明确事实的（参数量、上下文、首发特性），宁可留空不要编。
- **`category`**：默认 `chat`，另有 `image`/`video`/`audio`/`speech`/`code`。
- **`icon`**：复用同公司既有值，**不要拿 company id 想当然**：
  `node -e 'console.log([...new Set(require("./src/data/models.json").models.filter(m=>m.company==="tencent").map(m=>m.icon))]'` → `['hunyuan']`，不是 `tencent`。缺 icon 会渲染空白。
- **`id`**：kebab-case 且全局唯一，沿用项目风格（`qwen-4-max` 而非 `qwen4-max`）。
- **日期**：用 `models.dev` 的 `release_date`；官方首发日更早时以官方为准并注明。

### 默认不收（经验判例，别反复纠结）

| 类型 | 例子 | 原因 |
|---|---|---|
| 同代领域外壳 | `GPT-6.2 Astra Healthcare`、`* Legal` | 只是检索索引 / harness，不是新世代；收了污染主线 |
| 翻译 / embedding / rerank / TTS 基础设施 | `Hy-MT3 Pro/Lite/Plus`、`Toolcall` | 本库以通用生成模型为主；要收需用户明确要求 |
| 新厂商 canonical 前缀 | `amazon/ergo-1.0`、`thinkingmachines/*`、`upstage/*` | 默认只处理已有公司；新增厂商走扩展模式 |
| 别名与微调壳 | `*-fast`、`*-preview`、`*-latest`、`Uncensored`、`Abliterated`、`(free)`、`TEE`、`(US)/(EU)`、`* Pro` 同代升级 | 不是独立发布 |
| 无 canonical 的单家转售 | 内部代号（`Flint`、`Hemmingway`、`SubQ Savant`） | 多为平台自建，跳过 |
| 补丁号 | `Mistral Large 4.0.8` 与 `4` | 同一模型 |

> 转售商数量是**信号不是噪音**：已被 10+ 家挂载、canonical 指向本地已有公司、本库却没有 → 大概率真缺口。
> 只被 1~2 家、名字像内部代号 → 跳过。

## 5. 写入并排序（顺手把定价写进去）

`models.dev` 的 `cost` 单位是 **USD / 百万 token**，直接搬运，**不要估算或推算**。
优先第一方 provider；第一方没定价就留空。**不要事后跑全库补价脚本**（会引入无谓 diff）。

```bash
node -e '
const fs=require("fs");
const p="src/data/models.json", d=JSON.parse(fs.readFileSync(p));
const add=[ /* {id,name,company,releaseDate,inputs,category,level,icon,note,cost?} */ ];
const has=new Set(d.models.map(m=>m.id));
const fresh=add.filter(m=>!has.has(m.id));
d.models.push(...fresh);
d.models.sort((a,b)=>b.releaseDate.localeCompare(a.releaseDate));
d.lastUpdated=fresh.reduce((a,m)=>m.releaseDate>a?m.releaseDate:a,d.lastUpdated);
fs.writeFileSync(p, JSON.stringify(d,null,2)+"\n");
console.log("added",fresh.length,"| total",d.models.length,"| lastUpdated",d.lastUpdated);
'
```

- JSON 字段名是 **`releaseDate`**（`YYYY-MM-DD`），不是 API 的 `release_date`。
- 保持 `releaseDate` 倒序，diff 才只有新增块。除 `lastUpdated` 外不要动元数据。
- `lastUpdated` 要随新增条目推进，否则下次同步的窗口会漏掉它们。
- `cost` 对象 `{input, output, cacheRead?}`，类型见 `src/types.ts`；`cache_read` → `cacheRead`。
- 倍率在 UI 端算（`src/lib/price.ts`），不要写死进 JSON：混合成本 = `input × 3 + output`，锚点 `GPT 5.2` = 1×。
- 收尾 `git diff --stat -- src/data/models.json`：应只有 `lastUpdated` 一行 + 新增块；出现其它改动说明误改了旧数据。

## 6. 验证（必做，但只查动过的公司）

```bash
pnpm exec tsc -b && pnpm lint && pnpm build
```

主线正则自检（把对象换成这次动过的公司；没动主线旗舰可跳过）：

```bash
node -e '
const m=require("./src/data/models.json").models;
const re={minimax:/^MiniMax M\d/,stepfun:/^Step \d/,alibaba:/^Qwen(-| )?[1234]/};
for(const [c,r] of Object.entries(re)){
  const hit=m.filter(x=>x.company===c&&x.category==="chat"&&r.test(x.name)).sort((a,b)=>a.releaseDate.localeCompare(b.releaseDate));
  console.log(c,hit.length,"条命中；最新：",hit.at(-1)?.name,hit.at(-1)?.releaseDate);
}'
```

最新一条必须是刚添加的旗舰/主线变体，否则把 `src/lib/race.ts` 的 `MAINLINE` 版本号范围扩一位。
没新增厂商 → 不用动 `companies.json` / `MAINLINE`。`pnpm build` 的「chunk > 500 kB」是既有警告，忽略。

---

# 扩展模式（仅用户显式要求时执行）

触发词：「补覆盖 / 查缺口 / 全量审计 / 新增厂商 / 从更早开始」。默认快路径不要跑这些。

## A. 时间跨度与逐家比对

```bash
node -e '
const m=require("./src/data/models.json").models, by={};
for(const x of m)(by[x.company]??=[]).push(x);
for(const [c,l] of Object.entries(by)){
  l.sort((a,b)=>a.releaseDate.localeCompare(b.releaseDate));
  console.log(c.padEnd(12),String(l.length).padStart(3),l[0].releaseDate,"->",l.at(-1).releaseDate);
}'

node -e '
const d=require("/tmp/models-dev.json"), m=require("./src/data/models.json").models;
const norm=s=>s.toLowerCase().replace(/[\s._-]+/g,"").replace(/\(.*?\)/g,"");
const mine=new Set(m.map(x=>norm(x.name)));
const t0=new Date(Date.now()-40*86400000).toISOString().slice(0,10);
const FIRST={openai:["openai"],anthropic:["anthropic"],google:["google"],xai:["xai"],
  deepseek:["deepseek"],moonshot:["moonshotai"],zhipu:["zhipuai","zai"],xiaomi:["xiaomi"],
  alibaba:["alibaba"],minimax:["minimax"],meta:["meta"],stepfun:["stepfun"],
  mistral:["mistral"],nvidia:["nvidia"],tencent:["tencent-tokenhub"]};
for(const [c,pids] of Object.entries(FIRST)){
  const names=new Map();
  for(const pid of pids){ const p=d[pid]; if(!p){console.log("!! 无此 provider:",pid);continue;}
    for(const mod of Object.values(p.models||{})){
      const dt=mod.release_date||""; if(dt<t0||dt.startsWith("1970")) continue;
      names.set(norm(mod.name||""),[dt,mod.name]); }}
  const miss=[...names.entries()].filter(([k])=>!mine.has(k)).map(v=>v[1]);
  console.log(c.padEnd(11),"官方",String(names.size).padStart(3),"未收录",String(miss.length).padStart(3),
    miss.map(x=>x[0]+" "+x[1]).join(", "));
}'
```

- 第一方会漏收自家模型（如 `hy4-flash` 只在转售商），所以「零新增」不等于真没有，必须配 B。
- provider id 不直观：`moonshotai` / `zhipuai`+`zai` / `tencent-tokenhub`；`!! 无此 provider` 必须处理。
- `baidu`/`inclusionai`/`liquid`/`microsoft`（MAI 只在 `github-copilot`）没有第一方 provider，此审计无效。

## B. 反向交叉验证（堵第一方漏收）

```bash
node -e '
const d=require("/tmp/models-dev.json");
const models=require("./src/data/models.json").models;
const norm=s=>s.toLowerCase().replace(/[^a-z0-9]/g,"");
const mineN=new Set(models.map(x=>norm(x.name)));
const last=require("./src/data/models.json").lastUpdated;
const g=new Map();
for(const pid of Object.keys(d)) for(const m of Object.values(d[pid].models||{})){
  const dt=m.release_date||""; if(dt<last||dt.startsWith("1970")) continue;
  const cid=m.canonical_model_id||"";
  if(!cid||mineN.has(norm(m.name))) continue;
  (g.get(cid)??g.set(cid,[]).get(cid)).push({dt,name:m.name,pid});
}
[...g.entries()].filter(([,v])=>v.length>=3)
  .sort((a,b)=>b[1].length-a[1].length)
  .forEach(([cid,v])=>{
    const clean=v.find(x=>!/free|uncensored|abliterated|\(/i.test(x.name))??v[0];
    console.log(String(v.length).padStart(3),"家 |",cid,"|",clean.name,"|",clean.dt);
  });
'
```

空输出 = 本库已追上快照，正常。全是 `*-coding-plan` 的：归属可信但 `cost` 全 0，收条目、定价留空、别断言模态细节。

## C. 新增厂商

1. `src/data/companies.json` 加条目（含 icon / color / tier / rank / rankNote）。
2. `src/assets/icons/` 加 SVG + `src/data/icons.ts` 注册；缺 icon 会渲染空白。
3. `src/lib/race.ts` 的 `MAINLINE` 加一条正则。
4. 一条模型不值得新建 company + icon 时，直接跳过。

## D. 历史补价（仅明确要求）

```bash
node -e '
const d=require("/tmp/models-dev.json"), mine=require("./src/data/models.json").models;
const norm=s=>s.toLowerCase().replace(/[\s._-]+/g,"").replace(/\(.*?\)/g,"");
const OFF=["openai","anthropic","google","xai","deepseek","moonshotai","zhipuai","zai","xiaomi",
  "alibaba","minimax","meta","stepfun","mistral","nvidia","baidu","tencent-tokenhub"];
const bucket=new Map();
for(const pid of Object.keys(d)) for(const m of Object.values(d[pid].models||{})){
  const c=m.cost; if(!c||typeof c.input!=="number"||typeof c.output!=="number") continue;
  if(c.input<=0&&c.output<=0) continue;
  const k=norm(m.name||""); (bucket.get(k)??bucket.set(k,[]).get(k)).push({pid,c});
}
let hit=0;
for(const m of mine){
  if(m.cost) continue;
  const cands=bucket.get(norm(m.name)); if(!cands) continue;
  const off=cands.filter(x=>OFF.includes(x.pid));
  const pick=(off.length?off:cands).sort((a,b)=>a.c.input-b.c.input)[0];
  m.cost={input:pick.c.input,output:pick.c.output};
  if(typeof pick.c.cache_read==="number") m.cost.cacheRead=pick.c.cache_read;
  hit++;
}
console.log("cost covered",hit,"/",mine.filter(m=>m.cost).length,"of",mine.length);
'
```

覆盖率约 70%，缺的多是按张/秒计价的图像视频音频与极新模型，属正常。
**第一方没定价就留空**；转售商价格常差 2~3 倍，不能按比例倒推官方价。

---

## 不要做的事

- ❌ 用户没说就跑扩展审计 / 新增厂商 / 补历史锚点 / 全库补价。
- ❌ 凭记忆写日期——用 API 或官方公告。
- ❌ 全站爬官网、用搜索摘要当日期来源。
- ❌ 虚构旗舰或补假日期来让图好看；空输出是正常结果，别硬凑。
- ❌ 用转售商价格比例倒推官方价——取不到就留空。
- ❌ 把同代领域外壳（`Healthcare`/`Legal`）、基础设施模型、`fast`/`preview`/`uncensored` 别名当成新发布。
