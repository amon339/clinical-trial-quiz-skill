# Clinical Trial Quiz Skill

一个面向 Codex 的临床试验出题 Skill。它可以根据用户提供或指定的法规、指南、SOP、研究方案、研究者手册、培训材料等内容，生成题目、参考答案、解析和依据定位。

## 主要能力

- 命题前确认题目数量、难度和题型
- 支持单选、多选、判断、简答和案例分析题
- 支持按数量或比例混合题型与难度
- 默认将试题和答案解析分开，便于直接考试
- 要求每道题可追溯到命题资料，避免虚构条款或页码
- 检查答案唯一性、题目重复和资料版本冲突

## 安装

将本仓库克隆到 Codex Skills 目录：

```bash
git clone https://github.com/amon339/clinical-trial-quiz-skill.git ~/.codex/skills/clinical-trial-quiz
```

重新启动 Codex 或开启新任务后即可使用。

## 使用示例

```text
使用 $clinical-trial-quiz，根据我上传的 ICH E6(R3) 生成一套考试题。
```

Skill 会先询问尚未提供的命题参数，例如：

```text
请告诉我需要多少题、难度，以及题型（单选、多选、判断、简答、案例分析或混合比例）。
```

也可以一次性给出完整要求：

```text
根据这份 GCP 培训材料出 20 题：简单 30%、中等 50%、困难 20%；
单选 10 题、多选 5 题、判断 5 题。
```

## 仓库结构

```text
clinical-trial-quiz-skill/
├── SKILL.md
├── agents/
│   └── openai.yaml
├── LICENSE
└── README.md
```

## 免责声明

本项目用于培训和知识测评辅助。生成内容应由具备相应资质或经验的人员结合适用法规、资料版本和机构要求复核，不构成医学、法律或监管意见。

## License

[MIT](LICENSE)
