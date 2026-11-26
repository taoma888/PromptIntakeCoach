# Prompt Intake Coach

一句「帮我写一条 AI 科普口播」往往还缺几个关键信息。Prompt Intake Coach 会先问你几个容易回答的选择题，再把你的回答整理成可以复制、修改的提示词。

## 在 Codex 中安装

在终端运行以下命令，然后新开一个 Codex 对话。

```sh
mkdir -p ~/.codex/skills
git clone https://github.com/taoma888/PromptIntakeCoach.git ~/.codex/skills/prompt-intake-coach
```

## 试一次

在对话中输入：

> 用 $prompt-intake-coach 帮我准备一条介绍 AI 工具的短视频口播提示词。

它会利用你已经提供的背景，每轮问一到三个会影响结果的问题。例如，观众是第一次接触 AI 的人，还是已经在使用这款工具的人？你可以直接选，也可以用自己的话补充。

如果你选择「刚接触 AI 的观众」「用一个例子演示」「口语化」，最后的初稿可以是这样：

> 为刚接触 AI 的观众写一条 40 秒的中文口播稿。用「请 AI 帮我写周报」举例，展示补充读者和用途前后的提问方式。开场直接进入场景，结尾给一句观众可以复制的提问。使用日常用语。

技能会把待确认的假设列在初稿后面。你可以先改稿，也可以明确要求 AI 用这份提示词执行任务。

## 文件

- [访谈流程和输出格式](SKILL.md)
- [14 个提示词框架的字段与选用提示](references/framework-catalog.md)
- [Codex 展示名称与调用配置](agents/openai.yaml)

本技能由 Markdown 和 YAML 组成，无需安装运行库。开源协议见 [MIT License](LICENSE)。
