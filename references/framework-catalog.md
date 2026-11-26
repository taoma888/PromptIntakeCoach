# 14 个 Prompt 框架

本表按用户提供的两张图片整理。不同资料对缩写的展开可能不同；用户指定版本时，以用户提供的内容为准。字段是可选的提问维度，不是每个 Prompt 都必须填满的表格。

| 框架 | 字段（按图片中文意整理） | 常见适用场景 |
|---|---|---|
| A.P.E | Action 行动；Purpose 目的；Expectation 期望 | 快速描述任务、用途和结果 |
| B.R.O.K.E | Background 背景；Role 角色；Objective 目标；Key Results 关键结果；Evolve 改进 | 有背景、结果标准并需要迭代的复杂任务 |
| C.O.A.S.T | Context 背景；Objective 目标；Action 行动；Scenario 场景；Task 任务 | 情境明确、需要按场景执行的任务 |
| T.A.G | Task 任务；Action 行动；Goal 目标 | 简短直接的任务指令 |
| R.I.S.E | Role 角色；Input 输入；Steps 步骤；Expectation 期望 | 给定材料并要求按步骤处理 |
| T.R.A.C.E | Task 任务；Request 请求；Action 操作；Context 上下文；Example 示例 | 需要提供背景、操作要求和输出示例的任务 |
| E.R.A | Expectation 期望；Role 角色；Action 行动 | 先明确成果，再指定角色和行动的简短任务 |
| C.A.R.E | Context 上下文；Action 行动；Result 结果；Example 示例 | 需要把情境、交付结果和示例说清楚 |
| R.O.S.E.S | Role 角色；Objective 目标；Scenario 场景；Expected Solution 解决方案；Steps 步骤 | 复杂问题的方案设计与分步处理 |
| I.C.I.O | Instruction 指令；Context 背景；Input Data 输入数据；Output Indicator 输出引导 | 基于明确材料生成格式化输出 |
| C.R.I.S.P.E | Capacity and Role 能力与角色；Insight 洞察；Statement 声明；Personality 个性；Experiment 实验/示例 | 需要角色、背景见解、表达风格或多个示例的创作任务 |
| R.A.C.E | Role 角色；Action 行动；Context 上下文；Expectation 期望 | 兼顾角色、任务背景和预期交付的通用任务 |
| TASTE | Task 任务；Audience 受众；Structure 结构；Tone 语气；Example 示例 | 文章、邮件、文案等有读者和风格要求的内容 |
| ALIGN | Aim 目标；Level 难度级别；Input 输入；Guidelines 指导原则；Novelty 新颖性 | 需要限定难度、材料边界、规则或原创程度的内容 |

## 选用提示

- 简单请求优先用少量字段，不为套框架而加角色、步骤或示例。
- 文章和传播内容通常优先考虑受众、结构、语气，可参考 TASTE。
- 有明确数据或材料的任务，优先保留输入及其边界，可参考 I.C.I.O、R.I.S.E 或 T.R.A.C.E。
- 复杂方案可结合背景、目标、限制、步骤和验收标准，可参考 B.R.O.K.E、C.O.A.S.T 或 R.O.S.E.S。
- 当难度、遵循规则或原创要求会改变答案时，再加入 ALIGN 对应字段。
- 多个框架重叠时选一个主框架，再补充少量必要字段；不要重复询问同一信息。
