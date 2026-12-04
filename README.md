# FreeModels

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/E1V62BT4K7)

聚合多家 AI provider 的免费 / 试用模型清单，统一为 OpenAI 兼容 JSON。每天自动同步、跨 provider 模型识别、自动生成文档索引、企业微信变更通知。

🌐 **在线访问**：<https://ofind.cn/FreeModels/>

## OpenAI Client Drop-in

FreeModels 的所有 JSON 都严格兼容 OpenAI `/v1/models` 响应 schema —— 含 `object: "list"` 顶层 + 每条 model 的 `id` / `object: "model"` / `created` / `owned_by` 标准字段。**任何标准 OpenAI client（LobeChat / NextChat / OneAPI / Dify / Cherry Studio）都能 drop-in 把 FreeModels 当 model 索引服务用**：

```
配置 BaseURL：https://ofind.cn/FreeModels/v1
# OpenAI client 会自动调 GET {BaseURL}/models, 拉到 OpenAI 标准格式的 model 列表
# (含 673 个免费/试用模型 + 扩展字段 is_free / capabilities / tier 等)
```

直接 `curl` 验证：

```bash
curl https://ofind.cn/FreeModels/v1/models | jq '.data[0]'
# {"id": "glm-4.6", "object": "model", "created": ..., "owned_by": "bigmodel", ...}

# 备用路径 (带 .json 扩展名, 强制 Content-Type: application/json):
curl https://ofind.cn/FreeModels/v1/models.json
```

每条 model 的 `id` 字段就是 **POST body.model 直接填的字符串**（raw API id, 跟上游 `/v1/models` 返回完全一致）。跨 provider 同名 model 通过 `owned_by` 字段区分（如 `llama-3.1-8b` 在 Groq/Cerebras/SambaNova 同时存在是 3 条独立记录）。

> **Content-Type 提示**：`v1/models` 无扩展名, GitHub Pages 默认返回 `text/plain`. 大部分 OpenAI client (LobeChat / NextChat / Dify) 用 `response.json()` 直接 parse, 不依赖 Content-Type 头, 实际能正常工作. 严格依赖 Content-Type 的 client 可用 `v1/models.json` 备用路径, 或在 Cloudflare 配 Transform Rule force `application/json`.

## Provider 支持情况

> 该表由 `npm run generate-docs` 根据 `data/models.json` 自动更新。

<!-- AUTO-GENERATED:PROVIDER_INDEX_START -->
| Provider | 内部 ID | 总模型 | 免费 | 付费可试用 | 免费策略 | 注册 | API Key | 文档 | 数据 |
|---|---|---:|---:|---:|---|---|---|---|---|
| —  | `agnes` | 5 | 2 | 0 | — | — | — | — | [JSON](https://ofind.cn/FreeModels/data/providers/agnes/models.json) |
| [BigModel / 智谱 AI](https://open.bigmodel.cn)  | `bigmodel` | 57 | 10 | 0 | GLM Flash 等部分模型可免费使用，具体以官方价格页和控制台为准。 | [注册](https://open.bigmodel.cn) | [API Key](https://open.bigmodel.cn/usercenter/proj-mgmt/apikeys) | [文档](https://docs.bigmodel.cn) | [JSON](https://ofind.cn/FreeModels/data/providers/bigmodel/models.json) |
| [Cerebras](https://www.cerebras.ai)  | `cerebras` | 2 | 2 | 0 | 部分模型提供免费或限速使用，额度以官方控制台为准。 | [注册](https://cloud.cerebras.ai) | [API Key](https://cloud.cerebras.ai/platform/api-keys) | [文档](https://inference-docs.cerebras.ai) | [JSON](https://ofind.cn/FreeModels/data/providers/cerebras/models.json) |
| [Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai)  | `cloudflare` | 69 | 62 | 0 | 账户级每日 10,000 neurons 免费额度，所有 Workers AI 模型共享。 | [注册](https://dash.cloudflare.com/sign-up) | [API Key](https://dash.cloudflare.com/profile/api-tokens) | [文档](https://developers.cloudflare.com/workers-ai) | [JSON](https://ofind.cn/FreeModels/data/providers/cloudflare/models.json) |
| [Cohere](https://cohere.com)  | `cohere` | 35 | 35 | 0 | Trial key 永久免费：20 RPM、1000 requests/月，所有模型共享配额。 | [注册](https://dashboard.cohere.com/welcome/register) | [API Key](https://dashboard.cohere.com/api-keys) | [文档](https://docs.cohere.com) | [JSON](https://ofind.cn/FreeModels/data/providers/cohere/models.json) |
| [Gitee AI](https://ai.gitee.com)  | `gitee` | 205 | 36 | 92 | 部分模型完全免费，另有一批模型允许体验。 | [注册](https://ai.gitee.com) | — | [文档](https://ai.gitee.com/docs) | [JSON](https://ofind.cn/FreeModels/data/providers/gitee/models.json) |
| [GitHub Models](https://github.com/marketplace/models)  | `github` | 37 | 37 | 0 | 按 Copilot 订阅层级（Free / Pro / Pro+ / Business / Enterprise）限速，免费层有较严格的 input/output token 限制。 | [注册](https://github.com/join) | [API Key](https://github.com/settings/tokens) | [文档](https://docs.github.com/en/github-models) | [JSON](https://ofind.cn/FreeModels/data/providers/github/models.json) |
| [Google AI](https://ai.google.dev)  | `google` | 39 | 22 | 0 | Gemini API 部分模型提供免费层，通常带有 RPM / RPD / TPM 限制。 | [注册](https://aistudio.google.com) | [API Key](https://aistudio.google.com/app/apikey) | [文档](https://ai.google.dev/gemini-api/docs) | [JSON](https://ofind.cn/FreeModels/data/providers/google/models.json) |
| [Groq](https://groq.com)  | `groq` | 11 | 11 | 0 | 常见为开发者免费额度或限速体验，具体以官方控制台和价格页为准。 | [注册](https://console.groq.com) | [API Key](https://console.groq.com/keys) | [文档](https://console.groq.com/docs) | [JSON](https://ofind.cn/FreeModels/data/providers/groq/models.json) |
| [Kilo Code Gateway](https://kilo.ai)  | `kilo` | 15 | 15 | 0 | 官方目录中标记 isFree 的模型对匿名请求开放（无需 API key / 注册）：每 IP 200 requests/小时。免费路由可能记录 prompt 用于训练，见每条记录的 may_train_on_your_prompts。 | [注册](https://app.kilo.ai) | — | [文档](https://kilo.ai/docs/gateway/models-and-providers) | [JSON](https://ofind.cn/FreeModels/data/providers/kilo/models.json) |
| [LLM7.io](https://llm7.io)  | `llm7` | 7 | 7 | 0 | turbo 层模型可用免费 token 调用（在 dash.llm7.io 注册领取，无需付费）：100,000 tokens/24 小时，60 requests/分钟、250 requests/小时；官方声明免费额度可能随时下调。表内价格是按 token 计费费率。 | [注册](https://dash.llm7.io) | [API Key](https://dash.llm7.io) | [文档](https://docs.llm7.io/limits) | [JSON](https://ofind.cn/FreeModels/data/providers/llm7/models.json) |
| [LongCat](https://longcat.chat)  | `longcat` | 1 | 1 | 0 | 提供每日 token 免费额度，额度和模型范围以官方文档为准。 | [注册](https://longcat.chat) | [API Key](https://longcat.chat/platform/api-keys) | [文档](https://longcat.chat/platform/docs) | [JSON](https://ofind.cn/FreeModels/data/providers/longcat/models.json) |
| [NVIDIA AI](https://developer.nvidia.com/ai)  | `nvidia` | 81 | 18 | 0 | 公共 NIM 端点（build.nvidia.com 标记的免费模型）限速约 40 RPM / 10,000 requests/天，限速内不收费；官方 limits 页为准。 | [注册](https://build.nvidia.com) | [API Key](https://build.nvidia.com/explore/discover) | [文档](https://docs.api.nvidia.com/nim) | [JSON](https://ofind.cn/FreeModels/data/providers/nvidia/models.json) |
| [OpenRouter](https://openrouter.ai)  | `openrouter` | 17 | 17 | 0 | 免费模型通常带有请求频率或每日请求限制。 | [注册](https://openrouter.ai) | [API Key](https://openrouter.ai/settings/keys) | [文档](https://openrouter.ai/docs) | [JSON](https://ofind.cn/FreeModels/data/providers/openrouter/models.json) |
| [OVHcloud AI Endpoints](https://www.ovhcloud.com/en-gb/public-cloud/ai-endpoints/)  | `ovh` | 23 | 23 | 0 | 目录内模型支持匿名调用（无需注册、无需 API key）：每 IP 每模型 2 requests/分钟。带 API key 走 Public Cloud 按 token 计费（400 RPM/项目），表内 price_input/price_output 是该付费费率，不是匿名档费用。 | [注册](https://www.ovhcloud.com/en-gb/public-cloud/ai-endpoints/) | — | [文档](https://docs.ovhcloud.com/en/guides/public-cloud/ai-machine-learning/ai-endpoints-getting-started) | [JSON](https://ofind.cn/FreeModels/data/providers/ovh/models.json) |
| [SambaNova Cloud](https://cloud.sambanova.ai)  | `sambanova` | 19 | 19 | 0 | 新账户提供 $5 trial credits，有效期 3 个月。 | [注册](https://cloud.sambanova.ai) | [API Key](https://cloud.sambanova.ai/apis) | [文档](https://docs.sambanova.ai) | [JSON](https://ofind.cn/FreeModels/data/providers/sambanova/models.json) |
| —  | `sensenova` | 3 | 3 | 0 | — | — | — | — | [JSON](https://ofind.cn/FreeModels/data/providers/sensenova/models.json) |
| [iFlytek MaaS / 讯飞星辰](https://maas.xfyun.cn)  | `xingchen` | 42 | 7 | 0 | 第三方模型聚合（GLM/Qwen/DeepSeek 等）；部分模型 0 元开放，具体以控制台为准。 | [注册](https://maas.xfyun.cn) | [API Key](https://maas.xfyun.cn) | [文档](https://maas.xfyun.cn/docs) | [JSON](https://ofind.cn/FreeModels/data/providers/xingchen/models.json) |
| [iFlytek Spark / 讯飞星火](https://xinghuo.xfyun.cn)  | `xinghuo` | 6 | 1 | 0 | Spark Lite 永久免费但限速（5 并发）；其他 Spark 系列按 token 计费。 | [注册](https://xinghuo.xfyun.cn) | [API Key](https://console.xfyun.cn/services/cbm) | [文档](https://www.xfyun.cn/doc/spark) | [JSON](https://ofind.cn/FreeModels/data/providers/xinghuo/models.json) |
<!-- AUTO-GENERATED:PROVIDER_INDEX_END -->

## 数据规模

> 该表由 `npm run generate-docs` 自动更新。

<!-- AUTO-GENERATED:STATS_START -->
| 维度 | 数量 |
|------|-----:|
| Provider | 19 |
| 模型总数 | 674 |
| 免费模型 (`is_free=true`) | 328 |
| 付费可试用 (Gitee 体验等) | 92 |
| 模型家族 | 562 |
| 跨 Provider 家族 | 69 |
| · 限速免费 | 191 |
| · 日 token 配额 | 70 |
| · 永久免费 | 46 |
| · 试用 credits | 21 |
<!-- AUTO-GENERATED:STATS_END -->

## 免费模型

> 该区块由 `npm run generate-docs` 自动更新。

<!-- AUTO-GENERATED:FREE_MODELS_START -->
共 **328** 个免费模型（限速免费 191 个、日 token 配额 70 个、永久免费 46 个、试用 credits 21 个）。

完整列表及按机制筛选：
- [全部免费模型](https://ofind.cn/FreeModels/data/views/free/models.json)
- [永久免费](https://ofind.cn/FreeModels/data/views/free-permanent/models.json)
- [限速免费](https://ofind.cn/FreeModels/data/views/free-rate-limited/models.json)
- [配额免费](https://ofind.cn/FreeModels/data/views/free-quota/models.json)
- [付费可试用](https://ofind.cn/FreeModels/data/views/paid-trial/models.json)
<!-- AUTO-GENERATED:FREE_MODELS_END -->

## 直接使用预编译 JSON（推荐 API 消费方）

所有数据文件已部署在 GitHub Pages，**无需自己跑同步**，直接 fetch 即可。

### 主数据

```bash
# 全量数据（包含所有字段）
curl https://ofind.cn/FreeModels/data/models.json
```

### 按视图过滤

```
https://ofind.cn/FreeModels/data/views/<view>/models.json
```

| 视图 | 内容 |
|------|------|
| `all` | 全部模型 |
| `free` | `is_free=true`（含所有免费机制） |
| `free-permanent` | `free_mechanism=permanent`（永久免费） |
| `free-rate-limited` | `free_mechanism=rate-limited`（限速免费） |
| `free-quota` | `free_mechanism` ∈ `daily-tokens` / `monthly-tokens` / `trial-credits`（配额免费） |
| `paid-trial` | 付费但可试用调用（`is_free=false && trial_scope=all`，如 Gitee 体验） |
| `reasoning` | 推理模型 |
| `multimodal` | 多模态 |
| `tool-use` | 支持工具调用 |
| `fast` | 快速档位 |
| `premium` | 高性能档位 |
| `small` | 小型模型 |
| `large` | 大型模型 |

```bash
# 例：只看永久免费（无限制）
curl https://ofind.cn/FreeModels/data/views/free-permanent/models.json

# 例：付费可试用（如 Gitee 体验）
curl https://ofind.cn/FreeModels/data/views/paid-trial/models.json
```

### 按 Provider 过滤

```
https://ofind.cn/FreeModels/data/providers/<provider>/models.json
```

可选 provider：`gitee` / `bigmodel` / `cerebras` / `google` / `groq` / `longcat` / `nvidia` / `openrouter` / `xunfei`

```bash
# 例：只看 OpenRouter
curl https://ofind.cn/FreeModels/data/providers/openrouter/models.json
```

### 缓存特性

- CDN 缓存最长 10 分钟（Fastly + Cloudflare）
- 数据每天 02:00 UTC 自动刷新
- 强制刷新：`Cache-Control: no-cache` 或附 `?t=<timestamp>` 绕过

### JS 端示例

```javascript
const res = await fetch('https://ofind.cn/FreeModels/data/views/free-permanent/models.json');
const { data } = await res.json();
const reasoning = data.filter(m => m.is_reasoning);
console.log(`${reasoning.length} 个免费推理模型`);
```

## 数据格式示例

每条 model 严格符合 OpenAI `/v1/models` 标准（前 4 个字段），扩展字段做增强：

```json
{
  "id": "qwen/qwen3-coder:free",
  "object": "model",
  "created": 713746669,
  "owned_by": "openrouter",
  "provider": "openrouter",
  "name": "Qwen: Qwen3 Coder 480B A35B (free)",
  "context_size": 1048576,
  "context_label": "1M",
  "price_input": 0,
  "price_output": 0,
  "is_free": true,
  "free_mechanism": "rate-limited",
  "free_quota": { "notes": "Free models limited to 20/min" },
  "trial_scope": "specific",
  "model_family": "qwen3-coder",
  "model_variant": "instruct",
  "capabilities": ["chat", "text-generation", "code-generation"],
  "tags": ["reasoning", "text-generation", "tool-use", "chat", "code-generation"],
  "tier": "large",
  "performance_level": "high"
}
```

字段说明：
- **`id`** 是 raw API id —— POST body.model 直接填这个字符串
- **`owned_by`** 是 OpenAI 标准字段，等于 FreeModels 内部 `provider`（两者并存兼容老消费方）
- **跨 provider 同名 model 合法共存** —— 复合主键 `(owned_by, id)`，例如 `llama-3.1-8b` 在 Groq/Cerebras/SambaNova 同时存在是 3 条独立记录
- **价格货币和单位** 上提到顶层 `providers[<id>].priceCurrency` / `priceUnit`（per-provider 唯一，model 数据瘦身）

### 免费定义

> **`is_free = true`** = 在某种限制下（速率 / 配额 / 试用 credits）可以**不付费**调用。

`free_mechanism` 描述具体机制：`permanent` / `rate-limited` / `daily-tokens` / `monthly-tokens` / `trial-credits` / `preview`。

`free_quota` 给出具体数值（rpm、tokens_per_day、total_credits 等）。

> 注意：`daily-tokens` / `trial-credits` 类免费模型上同时携带的 `price_input` / `price_output` 是**配额用完或 credits 耗尽后的付费价**（如 Cloudflare Workers AI 超出每日 neurons 配额、SambaNova/Cerebras 用尽 $5 试用 credits），与 `is_free = true` 并不矛盾。

完整字段定义：[docs/fields.md](./docs/fields.md)

## 文档索引

| 文档 | 说明 |
|------|------|
| [docs/README.md](./docs/README.md) | 文档总目录 |
| [docs/architecture.md](./docs/architecture.md) | 数据流、聚合管线、缓存策略 |
| [docs/fields.md](./docs/fields.md) | 字段定义、taxonomy、family 规范化 |
| [docs/conventions.md](./docs/conventions.md) | 代码约定（价格单位、命名、缓存 IO） |
| [docs/providers/README.md](./docs/providers/README.md) | Provider 接入索引、免费策略与详细文档 |
| [docs/llm-and-notify.md](./docs/llm-and-notify.md) | GitHub Models 与企业微信通知 |
| [docs/deployment.md](./docs/deployment.md) | CI workflows、Pages、CDN |
| [docs/adding-provider.md](./docs/adding-provider.md) | 新增 Provider 步骤与模板 |
| [CLAUDE.md](./CLAUDE.md) | Claude Code agent 上下文 |

## 命令

```bash
npm install
npm run sync-models                       # 全量同步模型 JSON
npm run generate-docs                     # 根据 data/models.json 生成 README / Provider 文档
npm run sync                              # 同步模型 JSON 并生成文档
npm run sync-models -- --provider=gitee   # 仅跑某个 provider
npm run sync-models -- --strict           # 异常时退出码 2
npm run sync-models -- --no-notify        # 跳过通知
SKIP_LLM=1 npm run sync-models            # 跳过 LLM
npm run typecheck

# 本地预览前端
npx serve .
# 访问 http://localhost:3000/website/dev.html
```

## 环境变量

| 变量 | 必需 | 用途 |
|------|------|------|
| `GITHUB_TOKEN` | CI 自动 / 本地可选 | GitHub Models API 调用（家族 LLM 兜底） |
| `WECHAT_QYAPI_ID` | 可选 | 企业微信 webhook key |
| `SKIP_LLM` | 可选 | 设为 `1` 跳过 LLM |

## 项目结构

```
.
├── scripts/hub/                  # 聚合脚本
│   ├── aggregator.ts             # 入口
│   ├── docs-generator.ts         # README / Provider 文档生成器
│   ├── providers/                # Provider 插件（自动发现）
│   ├── enhancer.ts               # 能力推断
│   ├── analyzer.ts               # tier/speed 推断
│   ├── evaluator.ts              # 缓存 + view 输出
│   ├── taxonomy.ts               # 能力标签枚举
│   ├── family.ts                 # 家族规范化
│   ├── llm.ts                    # GitHub Models 客户端
│   ├── notify.ts                 # 企业微信通知
│   └── types.ts                  # 共享类型
├── data/
│   ├── models.json               # 主输出
│   ├── providers/<name>/         # 按 provider 过滤
│   ├── views/<view>/             # 按视图过滤
│   ├── capability-cache.json
│   ├── llm-cache.json
│   └── llm-budget.json
├── website/                      # 前端
├── docs/                         # 技术文档
├── .github/workflows/            # 同步 workflow
└── CLAUDE.md                     # Agent 上下文
```

详见 [docs/architecture.md](./docs/architecture.md)。

## License

MIT
