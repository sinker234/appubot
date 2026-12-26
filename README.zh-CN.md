# AppuBot（中文说明）

> 本仓库是 [sarthakguptadev/AppuBot](https://github.com/sarthakguptadev/AppuBot) 的 fork / 镜像，保留上游的 Apache-2.0 许可证与署名。原项目作者为 Sarthak Gupta，官网为 https://appu.bot 。本仓库未改动程序功能，仅新增本中文说明。英文原文见 [README.md](README.md)，许可证见 [LICENSE](LICENSE)，署名与第三方声明见 [NOTICE](NOTICE) 与 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

## 名称

**AppuBot**（一个词；Appu 也是应用里第一个机器人的名字）。

## 是什么

AppuBot 是一个开源桌面 AI Agent 应用，可运行在 macOS、Windows 和 Linux 上。它可以创建多个机器人，每个机器人有自己的名字、形象、职责、记忆和所用 AI；机器人能在你真实的电脑应用中点击、输入和滚动完成任务，也可以多个机器人在同一“房间”里分工协作。

它定位为开源版 Grok Bot 替代方案，但**不是 xAI 官方产品，也不赠送 Grok 或其他模型额度**。本地应用本身免费、无需 AppuBot 账号、无需绑卡；真正的大模型来自你自己已有的 AI 账号、OpenCode 免费模型，或本地模型。

主要能力：

- 在真实应用中操作（办公软件、浏览器、记账软件等有窗口的应用），操作过程可见，可随时接管；
- 多机器人团队协作，各自独立职责、记忆与模型；
- 演示一次后保存为技能，下次按同样方式执行；
- 定时任务，例如工作日早上汇总收件箱、每周生成报告；
- 通过桌面端、手机端、Telegram、WhatsApp、Slack、Discord、iMessage 或语音与机器人对话；
- 连接 Gmail、Notion、Slack、GitHub、Google Calendar 等账号（由你决定每个机器人能用哪些）；
- 接收和发送文件（收据、PDF、表格、语音等）。

## 配置方法

### 1. 安装

从上游正式发布页下载与你的系统对应的安装包：

- 发布页：https://github.com/sarthakguptadev/AppuBot/releases/latest
- 官网免费页：https://appu.bot/free

支持 Mac（Apple silicon / Intel）、Windows（x64 / Arm）、Linux（AppImage / Debian·Ubuntu 的 .deb），另有 iOS 与 Android 手机端。安装后打开应用即可，官方包会自动更新。

在 Mac 上，机器人第一次使用你的应用时，系统会要求授予“辅助功能”和“屏幕录制”权限，应用内会提示去哪里开启。只在你理解用途后授予。

### 2. 接入模型账号

首次打开后按提示选择 AI：应用会寻找你已经登录的账号，或让你在应用内登录。**不需要填写 API Key**；每个机器人可以选不同的 AI，之后也能切换。

| 选择 | 使用的账号 / 来源 | 说明 |
| --- | --- | --- |
| Claude Code | 你自己的 Claude 账号 | 消耗你 Claude 计划的额度 |
| Codex | 你自己的 ChatGPT 账号 | 消耗你 ChatGPT 计划的额度 |
| Grok | 你自己的 Grok / SuperGrok 账号 | 没有 Grok 账号就用不了 Grok，AppuBot 不送额度 |
| Cursor | 你自己的 Cursor 账号 | 消耗你 Cursor 计划的额度 |
| GitHub Copilot | 你自己的 Copilot 账号 | 消耗你 Copilot 计划的额度 |
| OpenCode | 免费模型（免账号），或你登录的服务商 | 没有付费 AI 订阅时优先试这个 |
| Ollama（本地模型） | 你电脑上本地运行的模型 | 适合离线/隐私场景；速度和智力取决于你的硬件与模型大小，小模型明显弱于云端大模型。入口位置以你安装版本设置页显示为准（通常经 OpenCode / 本地服务商接入） |

选好模型后，直接用一句话给机器人派活即可，例如“把下载文件夹里的收据做成这个月的费用报表”。

### 3. 接入 Telegram

1. 在 Telegram 里通过官方的 BotFather 创建一个你自己的机器人，并复制它给你的 token；
2. 在 AppuBot 中打开 **Settings（设置）› Connections（连接）**，在目标机器人旁点 **Add channel（添加渠道）**，选择 Telegram，粘贴 token；
3. 按页面显示的配对码，向你的 Telegram 机器人发送一次配对指令完成绑定。

WhatsApp、Slack、Discord、iMessage 也在同一个 Add channel 入口里。只有你批准的人才能通过这些渠道给机器人发消息。**token 等同于机器人密码，不要发给任何人，也不要提交到 GitHub。**

### 4. 定时任务

直接用自然语言给机器人安排周期任务即可，例如：

- “每个工作日早上 9 点，告诉我昨夜有哪些需要我处理的新邮件。”
- “每周一生成上周的销售汇总报告。”

给任务写清时间、频率、数据来源和交付形式；涉及发送、付款等动作时，机器人应先征求你批准（见下方风险提示）。

### 5. 云版（可选，不买也能用）

本地版在你自己的电脑上免费运行。AppuBot Cloud 是可选付费项：给机器人一台云电脑，你关机时它也能继续工作，可远程观看桌面并接管。

| 套餐 | 价格 | 说明 |
| --- | --- | --- |
| Free | $0 | 用你自己的电脑 |
| Starter | $19 / 月 | 1 人，2 vCPU / 4 GB 内存 / 12 GB 存储 |
| Pro | $49 / 月 | 最多 2 人，4 vCPU / 8 GB 内存 / 20 GB 存储 |
| Ultra | $109 / 月 | 最多 5 人，4 vCPU / 32 GB 内存 / 80 GB 存储 |

Starter / Pro 有 3 天 $1 试用，**试用后会自动续费**，不想续费要提前在官网账号页取消。价格以 https://appu.bot/pricing 为准。

## 风险提示

- **权限很大**：它能点按你的真实应用、读取屏幕、把登录凭据存进它自己的保险库。先用测试账号/隔离环境试用，不要一上来就给主账号、钱包、重要邮箱全权限；发送、付款、使用已保存登录、执行高风险命令前应确认它确实会先征求你批准。
- **项目很新**：上游仓库创建不久、主要由一位独立开发者维护，成熟度和长期维护确定性有限。只从上游正式发布页下载，核对来源，不要用来历不明的二次打包。
- **遥测**：官方包会向 Databuddy 发送使用统计（功能/模型使用、任务情况、token 总量、应用错误；官方称不含消息、文件等内容）。介意的话可考虑自行从源码构建（自编译版不发送统计，但无签名、不自动更新）。
- **数据流向**：本地运行时，离开你电脑的主要是发给所选 AI 服务商的内容（与你自己使用该 AI 时相同）；手机连接电脑经中继转发，官方称端到端加密。云版则把机器人和数据放在云电脑上，隐私边界不同，按需选择。
- **费用边界**：App 免费 ≠ 模型免费。Claude / ChatGPT / Grok 等仍按你自己的订阅或额度计费；云版试用自动续费，记得取消。
- **商标与关联**：AppuBot 是独立项目，与 Anthropic、OpenAI、Anysphere、xAI、GitHub、Meta 等无关联、未获其背书；相关名称与商标归各自权利人所有。

## 许可证

Apache License 2.0，见 [LICENSE](LICENSE)。转载/分发时请保留许可证、NOTICE 与原作者署名。
