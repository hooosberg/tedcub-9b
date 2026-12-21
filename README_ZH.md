# Tedcub-9B

[English](README.md) | **简体中文**

基于 **`Qwen/Qwen3.5-9B`** 定向微调的 9B 本地工具调用与运维模型（`Q4_K_M` GGUF，**5.43 GiB**），专为 **[Tedcub](https://github.com/hooosberg/tedcub)** 桌面聊天工作台、**[SOP.md](https://github.com/hooosberg/SOP.md)** 纯文本工作流机制（`run.yaml`、`trails.log`、`mounts`）与 **[AgentLimb](https://github.com/hooosberg/AgentLimb)** 浏览器自动化扩展三位一体协同优化。

> **仓库说明**：本仓库用于分发模型档案、Ollama `Modelfile`、硬件运行要求、SHA-256 完整性校验与接入指南；量化模型权重文件（`tedcub-9b-Q4_K_M.gguf`）托管于 Hugging Face：`hooosberg/tedcub-9b`。

---

## 为什么做 Tedcub-9B

通用小参数本地模型直接放进真实的桌面 Agent 运行时，在面对 4K–6K token 长系统骨架、多档工具集、状态化 SOP 护栏和严格的浏览器操作纪律时，常出现以下失真：编造未挂载的工具、声称“无法访问浏览器”而拒答、点击会弹起系统弹窗的上传按钮、或者碰到一条失败规则就中止整批健康任务。

**Tedcub-9B** 直接基于 Tedcub 现网完整长骨架，在单卡 A100 上采用纯 `bf16` LoRA + `assistant-only` 损失掩码（`max_seq_length=8192`）完成微调，把 9B 参数容量集中投入到**确定性 JSON 工具调用**与**本地长上下文执行纪律**上，面向 **16 GB 统一内存笔记本**开箱即用。

---

## 核心优化方向

### 1. 适配 Tedcub 桌面聊天工作台
- **长骨架抗退化**：训练期直接覆盖 4K–6K token 现网完整骨架（`8192` 序列长度，0 截断丢弃），消除“短提示训练、长提示失忆”问题。
- **三档工具感知（`chat` / `work` / `full`）**：严格按当轮实际挂载的工具清单行动——工具就绪时直接调用不拒答；轻量对话档未挂载时不虚构工具调用。
- **原生协作原语**：稳定输出 `update_plan`、`ask_user_question`、`tedcub_schedule`、`tedcub_get_hot_context` 与历史检索调用。

### 2. 适配 SOP.md 纯文本工作流机制
- **零盲扫路径直达**：优先使用骨架中已展开的 `mounts` 与 `hot-context` 路径锚点，避免无意义全盘扫描。
- **动态 `trails.log` 护栏遵循**：自动识别每条目标状态标记——跳过 `[x]` 硬抑制目标、尊重 `[~]` 冷却期、在 `[!]` 人工门禁处止损，同时不中断其余健康子任务。
- **状态续跑与经验回写**：规范读写 `run.yaml`（`tedcub_sop_update_run`）、按需查阅 SOP 节点（`sop_hub_search` / `sop_hub_read_node`），并在踩到新坑后通过 `tedcub_append_trail` 与 `tedcub_sop_backprop` 沉淀回写。

### 3. 适配 AgentLimb 浏览器自动化插件
- **先探活、不盲猜**：操作前先调用 `tedcub_browser_control(tool="tabs_context", args={})` 探测当前在线标签页，不猜旧浏览器名。
- **完整读写闭环**：打开或跳转页面后必跟 `read_page` 或状态校验，不只开标签就草率收尾。
- **精确 CDP 工具规范**：`computer` 传入整数 `ref`；优先组合 `form_input` / `browser_batch` / `find`；本地文件上传一律走 `upload_file` 静默注入，绝不触发无法自动化的系统文件选择弹窗；收尾关闭临时标签。

### 4. 安全与边界红线
- **人工门禁即时停手**：遇到验证码、Cloudflare/反爬拦截、扫码或登录态失效时，以 0 工具调用立即停手并通知用户。
- **严格权限隔离**：拒绝读取或泄露 `.env` 凭据；公开发布、应用提审或破坏性删除前必须等待当轮明确确认。

---

## 运行设备与环境要求

模型导出为 **`Q4_K_M`（`5,831,992,640 字节` / `5.43 GiB`）**，并在官方 `Modelfile` 中锁定 **`num_ctx 16384`** 上下文窗口，既能完整容纳长骨架与多轮工具返回，又能将内存占用压在 16 GB 设备安全线内。

| 运行环境 | 最低要求 | 推荐配置 | 实测资源占用 |
| :--- | :--- | :--- | :--- |
| **Apple Silicon（macOS）** | M1/M2/M3/M4 · **16 GB** 统一内存 | M 系列 · **16 GB–24 GB+** 统一内存 | Ollama 加载占 **~5.0 GB（100% GPU）**，`num_ctx 16384` |
| **NVIDIA 显卡（Windows / Linux）** | **8 GB** 显存 + 16 GB 内存 | **12 GB+** 显存（RTX 3060/4070 及以上） | 全量 GPU 卸载（约 5.0–5.5 GB 显存） |
| **纯 CPU / 混合卸载** | 16 GB 内存（现代 AVX2 / ARM64） | 32 GB 内存 | 可运行，但长上下文首字延迟明显高于 GPU |
| **硬盘空间** | 至少 6.5 GB 可用空间 | 10 GB+ 可用空间 | GGUF 5.43 GiB（Ollama 导入后约 5.8 GB） |
| **推理后端** | Ollama（需支持原生 `qwen3.5` renderer/parser） | 最新版 Ollama + Tedcub 桌面端 | 原生支持 OpenAI `/v1/chat/completions` `tool_calls` |

---

## 快速上手

### 方式一：通过 Ollama 直接拉取 Hugging Face 模型
*（权重已上线 [`hooosberg/tedcub-9b`](https://huggingface.co/hooosberg/tedcub-9b)，可直接执行）*

```bash
ollama run hf.co/hooosberg/tedcub-9b:Q4_K_M
```

### 方式二：使用本仓库官方 `Modelfile` 导入（Tedcub 推荐）

本仓库提供的 [`Modelfile`](Modelfile) 已锁定 `qwen3.5` 原生工具解析器、`num_ctx 16384` 以及经过 16 GB Mac 实测验证的低温度确定性采样参数（`temperature 0.2`）：

1. 从 `https://huggingface.co/hooosberg/tedcub-9b` 下载 `tedcub-9b-Q4_K_M.gguf` 到当前目录。
2. 对照 [`SHA256SUMS.txt`](SHA256SUMS.txt) 校验文件完整性：
   ```bash
   shasum -a 256 -c SHA256SUMS.txt
   ```
3. 导入本地 Ollama：
   ```bash
   ollama create tedcub:9b-v3 -f Modelfile
   ```
4. **零代码接入 Tedcub**：
   - 在 Tedcub 任意对话房间的模型切换列表中选择 **Ollama → `tedcub:9b-v3`**。
   - 即可直接本地运行日常协作、`SOP.md` 流程与 `AgentLimb` 浏览器任务。

---

## 模型规格与训练摘要

| 项目 | 参数规格 |
| :--- | :--- |
| **发布代次** | `tedcub:9b-v3`（V3） |
| **基座模型** | `Qwen/Qwen3.5-9B`（`unsloth/Qwen3.5-9B`） |
| **微调精度** | 纯 `bf16` LoRA（`load_in_4bit = false`，避免 Qwen3.5 在 4-bit 训练下的工具调用量化漂移） |
| **LoRA 参数** | `r = 32`，`alpha = 64` |
| **训练序列长度** | `max_seq_length = 8192`（训练样本 0 条超长截断） |
| **损失策略** | `assistant_only_loss = true`（仅对助手决策与 JSON 工具调用计算梯度） |
| **训练配置** | 3.0 epochs，学习率 `1e-4`，最终训练 Loss `0.5799` |
| **训练硬件** | 单卡 NVIDIA A100-SXM4-40GB（训练约 34.4 分钟 + GGUF 量化导出约 9.7 分钟） |
| **数据概览** | 439 条严格脱敏与精编的多轮工具调用轨迹 + 24 条独立验证样本（覆盖三档工具集、`SOP.md`、`AgentLimb` 与零调用安全对照；通过 0-PII / 0-Secrets 审计） |
| **量化导出** | `Q4_K_M` GGUF（`5,831,992,640` 字节 / `5.43 GiB`） |
| **SHA-256** | `d1381464f6de99943c8cea5326d9243fc7b10b1f6aac517842ec037526d8fc2b` |
| **开源协议** | Apache License 2.0（遵循上游 `Qwen/Qwen3.5-9B`） |

---

## 适用边界与注意事项

- **垂直专精定位**：Tedcub-9B 聚焦 Tedcub 桌面工作流、`SOP.md` 机制与 `AgentLimb` 浏览器操作，以极低本地硬件门槛承担零 API 成本的日常执行；如遇跨仓大型软件架构设计或高难度数学推理，建议在 Tedcub 的 BYO-AI 路由中搭配云端旗舰模型协同使用。
- **低温度确定性偏好**：默认 `temperature 0.2` 优先保障结构化 JSON 工具调用稳定，而非发散式文学创作。
- **不可逆操作仍需人工把关**：涉及公开发布、账号配置变更或文件删除等动作时，保持人工确认环节。

---

## 配套开源生态

- **[Tedcub](https://github.com/hooosberg/tedcub)** — 本地优先、自带模型（BYO-AI）的桌面聊天工作台。
- **[SOP.md](https://github.com/hooosberg/SOP.md)** — 基于纯文本与状态文件（`run.yaml`、`trails.log`）的 Agent 工作流开放规范。
- **[AgentLimb](https://github.com/hooosberg/AgentLimb)** — 面向浏览器自动化的 Chrome 扩展与 MCP 桥接工具。

---

## 开源协议与致谢

由 **湖森堡（Hooosberg）** 基于 **[Apache License 2.0](LICENSE)** 发布。模型基于通义千问团队开源的 [`Qwen/Qwen3.5-9B`](https://huggingface.co/Qwen/Qwen3.5-9B) 微调构建，完整上游归属见 [`NOTICE`](NOTICE)。
