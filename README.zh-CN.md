# Agent Control Desk

**几个编程 Agent 可以同时工作，你不用同时盯着几个窗口。**

你让 Codex 检查后端测试，再让 Claude Code 核对前端文档。开完会回来，谁还在跑？谁在等你确认？已经做完的那份，去哪儿看结果？

Agent Control Desk（ACD）把本机 Codex、Claude Code、OpenCode 和 Pi 的任务放在一起。每项任务都保留自己的项目目录、执行者、会话和结果。点回其中一项，就能接着上次的对话补一句要求。

简体中文 · [English](README.md) · [下载 Mac 版](https://github.com/EmberRavager/agent-control-desk/releases/download/v0.1.10/Agent-Control-Desk-0.1.10-mac-arm64.dmg) · [所有版本](https://github.com/EmberRavager/agent-control-desk/releases) · [从源码运行](#从源码运行)

> **v0.1.10 测试版**　桌面包适用于 Apple Silicon Mac，采用 ad-hoc 签名，尚未通过 Apple 公证。Windows 原生构建和运行仍待验收。

## 同时跟进两个项目

选两个互不包含的测试目录。试试看，来回切换项目后，一句「这个也查一下」会发给谁。

| 在总控里做什么 | 为什么这一步有用 |
| --- | --- |
| 选后端项目和 Codex，发送「只读检查测试，列出没有覆盖的失败路径。」 | 任务记住了目标、目录和执行者。之后切换项目，这条线索还在。 |
| 选前端项目和 Claude Code，发送「核对 README 和启动脚本，列出不一致的地方。」 | 两项工作可以并行，各自保留对话和结果。 |
| 回到第一项，补一句「超时后的重试也查一下，先别改代码。」 | 补充要求回到原来的 Codex 会话，不会把前端任务也改掉。 |
| 打开消息中心，查看任务详情 | 先处理等待你回答或授权的问题，再对照原始要求检查每项结果。 |

再试一个变化。把两项工作都指向同一目录，你会看到任务排队。这样可以避免两个执行者同时改动同一目录里的文件。父子目录也会排队，ACD 还会检查已观测到的原生 Codex 会话是否占用了目录。它不会自动创建 Git worktree、合并改动或回滚文件。

想弄懂背后的设计，可以从[一句补充要求如何找到原任务](docs/routing.md)和[怎样判断任务是否交付](docs/completion-reports.md)开始。一个 Agent 发来「做完了」，你仍然需要知道它指的是哪项工作、改动在哪里、还有什么没验证。

## 安装与首次使用

1. **安装桌面端。** 下载 [DMG](https://github.com/EmberRavager/agent-control-desk/releases/download/v0.1.10/Agent-Control-Desk-0.1.10-mac-arm64.dmg) 或 [ZIP](https://github.com/EmberRavager/agent-control-desk/releases/download/v0.1.10/Agent-Control-Desk-0.1.10-mac-arm64.zip)，可用 [SHA256SUMS](https://github.com/EmberRavager/agent-control-desk/releases/download/v0.1.10/SHA256SUMS) 核对文件。将 `Agent Control Desk.app` 拷贝到「应用程序」。桌面包自带运行时。
2. **接入一个执行者。** 先在原生工具里完成安装、登录和配置，再到 ACD 的「连接」中勾选。找不到时手选可执行文件。启动检查通过后，仍需用实际任务核对权限。
3. **配置总控模型。** 打开「设置 → 模型接入」，选择服务商和模型。也可以用本地 Ollama 或 LM Studio。总控负责理解与分配，执行者继续使用各自的账号和模型。
4. **选一个测试目录。** 发出第一条只读任务。

> 检查这个项目的 README 和启动脚本，给出本地启动命令并标明依据。只读文件，不运行命令，不改代码。

在任务详情里检查工作目录、分配依据和回答。问答类任务返回答案后直接完成。产生文件等交付物的任务进入「待检查」，核对后选择「确认完成」或「继续修改」。

## 如何分配任务

默认先看项目排序，再看全局排序，最后考虑其他合格候选和总控建议。可以在「设置 → 任务分配」调整顺序。指名的执行者无法接单时，ACD 会说明原因并保留消息。任务归属不清时，先确认要跟进哪一项。

| 执行者 | 新建与续接 | 执行中追加 | 交互能力 |
| --- | --- | --- | --- |
| Codex | 支持 | 支持 | 部分原生授权与文字输入 |
| Claude Code | 支持 | 暂不支持 | 暂无交互授权 |
| OpenCode | 支持 | 暂不支持 | 原生授权选项 |
| Pi ≥ 0.84.3 | 支持 | 支持 | 确认、选择和文字输入 |

四个执行端都提供停止入口，已有改动会保留。OpenClaw、Hermes 和 DeepSeek Harness 目前只支持发现安装。详见[执行适配器](docs/agent-adapters.md)和[任务路由](docs/routing.md)。

## 常见操作

- **核对历史任务。** 先从本机记录中补查相关片段。来源明确、证据仍不足时，Codex 支持隔离的只读核实。对外部原生会话的观察限于 Codex，只读查看，不能通过 ACD 追加或停止。
- **保留工作习惯。** 在「设置 → 个人记忆」查看和修改偏好。明确指定的偏好可立即生效，自动提取的流程需要两个独立交付任务提供一致证据。[记忆的使用范围](docs/configuration.md#个人记忆)
- **定时执行。** 可直接创建单次、间隔、每日和每周计划。计划按固定执行者运行。电脑须保持唤醒，后台须运行。错过的触发不补跑，上一轮尚未结束时跳过本轮。
- **管理 Skill 和提醒。** 可扫描、预览和恢复技能，按需设置桌面提醒。个人微信支持绑定者单聊文字控制，仍在试用，手机送达、报告转发及部分系统通知行为尚待实机验证。
- **切换语言。** 在「设置 → 外观 → 语言」选择简体中文或英文。桌面端和 CLI 共用数据目录时沿用同一偏好，历史对话保留原文。

### 使用 CLI

先安装 Node.js ≥ 22.13.0 和 npm，下载 [CLI 安装包](https://github.com/EmberRavager/agent-control-desk/releases/download/v0.1.10/agent-control-desk-0.1.10.tgz) 后，在下载目录运行。

```bash
npm install --global ./agent-control-desk-0.1.10.tgz
acd --help
acd agents list
acd tasks
acd sessions
acd inbox
acd schedules
```

总控和执行者配置好后，在项目目录里用 `acd send "只读检查项目启动方式并汇报"` 发起任务。查看[开发指南](docs/development.md)了解指定执行者、设置排序和查询 JSON 结果的方法。

## 从源码运行

```bash
git clone https://github.com/EmberRavager/agent-control-desk.git
cd agent-control-desk
npm ci
npm test
npm run build
npm run desktop
```

桌面端会启动或复用后台。关闭窗口后默认驻留，退出桌面端也不会停止任务服务。要停掉服务，使用 `acd service stop`，或在构建后的源码目录执行 `node apps/cli/acd.mjs service stop`。

## 使用边界

- 任务状态保存在本机。相关对话、摘要和报告会发送到你选用的模型服务。凭证使用操作系统凭证存储。请先用测试项目确认数据范围。
- 连接中断后，如果某次执行结果不明，先核对实际产物和会话记录。ACD 不会自动接管或重跑这类任务。[恢复说明](docs/message-recovery.md)
- 任务难度评估和按难度自动选择执行模型仍属后续计划。当前自动分配决定由哪个 Agent 接单。

<details>
<summary>全部使用与开发文档</summary>

| 文档 | 内容 |
| --- | --- |
| [安装与分发](docs/distribution.md) | 桌面和 CLI 安装、升级、构建安装包 |
| [任务路由与分配](docs/routing.md) | 意图判断、执行者优先级、能力过滤和分配依据 |
| [原生会话观察](docs/native-observation.md) | Codex 会话同步、AI 任务摘要与数据范围 |
| [结果汇报](docs/completion-reports.md) | 交付判断、结果摘要、建议和重复报告处理 |
| [定时任务](docs/schedules.md) | 计划规则、触发记录、编辑和恢复边界 |
| [Skill 管理](docs/skills.md) | 扫描、预览、翻译、新建、回收与恢复 |
| [消息提醒](docs/notifications.md) | 消息中心、桌面提醒和后台驻留 |
| [个人微信](docs/wechat.md) | 配对、文字调控、推送设置与当前试用限制 |
| [消息与草稿恢复](docs/message-recovery.md) | 发送重试、重新判断、关窗恢复 |
| [配置与本地数据](docs/configuration.md) | 总控模型接入、凭证保存和本地数据目录 |
| [开发指南](docs/development.md) | 开发命令、CLI、工程结构和打包入口 |
| [架构说明](docs/architecture.md) | 后台、状态存储、执行适配器与接口 |
| [功能状态与验收](docs/product-status.md) | 实现范围、验证记录和待完成事项 |

</details>

欢迎通过 [emberravager@gmail.com](mailto:emberravager@gmail.com) 交流使用体验。提交改动前请阅读[贡献指南](CONTRIBUTING.md)。

[MIT](LICENSE) © 2026 EmberRavager。
