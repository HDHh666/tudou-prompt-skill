# Tudou · 土豆姐提示词助手

一个中文 Codex Skill。说出一个想法，Tudou 每轮只问一个会改变结果的问题。信息够了，它就把你的回答整理成一段可以直接发给另一个 AI 的提示词。

如果你不确定怎么开口，先说一句就行。

```text
$tudou 我想让 AI 帮我处理小店里回不完的客户消息。
```

## 一次对话会得到什么

下面是一个定制家具店的示例。

> **Tudou**　你想先让它挑出急着要回的消息、写好回复等你确认，还是直接回答常见问题？
>
> **你**　第二个。我们做定制家具，尺寸和价格不能瞎报。
>
> **Tudou**　这些数字平时是查价目表就能确定，还是每单都要问师傅？
>
> **你**　每单都要问师傅。我只会粘贴聊天记录，不接入微信。直接出提示词。

**可复制的成稿示例**

```text
根据下方微信聊天记录，替定制家具店起草一条发给客户的回复。由店员审核后手动发送。

区分客户和店员的发言，先回答尚未解决的问题，不重复询问客户已经提供的信息。
客户提到的尺寸和预算属于需求。只有记录明确表明师傅已经确认本单当前方案，
才能把相应数字写成成品尺寸或店铺报价。不要自行估价或套用其他订单。

信息不足时，只追问最影响师傅判断的一项。如果已经够用，告诉客户会请师傅核实，
不要承诺未经确认的时间。语气自然、简短，只输出一条可供审核的微信回复。

聊天记录
【粘贴对话，保留双方称呼】
```

## 安装

### 让 Codex 安装

复制本仓库首页的网址，替换下面的方括号部分，在 Codex 中发送这一句。

```text
$skill-installer 请从这个 GitHub 仓库安装 skills/tudou 目录中的技能。仓库地址为【粘贴仓库首页网址】
```

### 手动安装

1. 在 GitHub 仓库首页选择 **Code → Download ZIP**，解压[下载的源码包](https://docs.github.com/zh/repositories/working-with-files/using-files/downloading-source-code-archives)。
2. 打开解压后的 `skills` 文件夹，把其中的整个 `tudou` 文件夹复制到以下任一位置。目录不存在时可自行创建。

   | 使用范围 | 复制到 |
   | --- | --- |
   | Windows 当前用户的所有项目 | `%USERPROFILE%\.agents\skills\` |
   | macOS 或 Linux 当前用户的所有项目 | `~/.agents/skills/` |
   | 仅当前项目 | 项目根目录的 `.agents/skills/` |

3. 确认目录末尾是 `skills/tudou/SKILL.md`。打开 Codex，输入 `$tudou` 试用。如果没有出现，重启 Codex 后再试。已有同名技能时，先核对版本，避免重复安装。

更多安装位置和调用方式见 [OpenAI 的技能文档](https://learn.chatgpt.com/docs/build-skills)。本技能只有[对话指令](skills/tudou/SKILL.md)和[界面配置](skills/tudou/agents/openai.yaml)，不需要额外脚本、API 密钥或 pstack。

## 怎样让它配合你的节奏

| 你可以说 | Tudou 会怎么做 |
| --- | --- |
| `$tudou 我想做一个方便收纳的手机支架。` | 先澄清最影响设计的使用场景。 |
| `$tudou 帮我把这段旧提示词改成给生图模型用的。` | 保留已明确的限制，把模糊的形容词改成具体画面要求。 |
| `我也不确定，你帮我选。` | 采用合理的默认方案，说明重要假设。 |
| `先别问了，直接给我提示词。` | 用已有信息交稿，给缺少的关键材料留出填写位置。 |
| `把刚才那版缩短到 150 字，保留验收标准。` | 沿用之前确认的条件，交付完整修订稿。 |

默认交付一段提示词。想让 Codex 继续完成任务时，可以接着说“按这版执行”。换到新对话时，请一并提供提示词里提到的图片、数据或其他附件。

## 方法与致谢

本项目是独立制作的中文实现，灵感来自 Lauren Tan（[@poteto](https://x.com/poteto)）公开分享的 [pstack](https://github.com/cursor/plugins/tree/main/pstack)。其中 [reframe](https://github.com/cursor/plugins/blob/main/pstack/skills/reframe/SKILL.md) 帮助区分容易混淆的需求，[sharpen](https://github.com/cursor/plugins/blob/main/pstack/skills/sharpen/SKILL.md) 引导补充原始材料、专业方法和验证依据。本项目与原作者及 OpenAI 无官方隶属关系。

欢迎提交脱敏后的使用案例。请写明最初的想法、哪次追问让你觉得有用或多余，以及你希望成稿保留的关键信息。
