# Assignment · 作业与题面

[CS5495 · Explainable AI](../)　·　[Online notes · 在线手册](https://yqia03.github.io/Explainable-AI-CS5495-CityUHK/)

Start with the blank files. Select a target score and compare against a control before reading the [anonymized examples](Answers/). Model files and private datasets stay on Canvas.

先选解释目标，再用对照检验归因。模型和受限数据由 Canvas 提供。

| No. | Topic · 主题 | Open · 文件 |
| --- | --- | --- |
| 01 | Movie rating prediction · 影评预测 | [Notebook](01/assignment-01-starter.ipynb) |
| 02 | CNN explanations · 卷积网络解释 | [Notebook](02/assignment-02-starter.ipynb) · [Brief · 题面](02/assignment-02-brief.pdf) |

## Practice notes · 练习笔记

[在线阅读脱敏答案](https://yqia03.github.io/Explainable-AI-CS5495-CityUHK/Assignment/Answers/#item8) · [仓库归档](Answers/) · [下载 ZIP](https://github.com/yqia03/Explainable-AI-CS5495-CityUHK/releases/download/answers-2026a/CS5495-Answers-Public.zip)

从空白 Notebook 开始：先选清楚要解释的输出，再用对照检查归因。截止时间和提交要求以 Canvas 为准。

- **作业训练 1：选择解释目标**：挑两个模型输出。分别写清你要解释的是 logit、概率，还是两个输出的分差。
- **作业训练 2：反例和对照**：写下归因法声称找到了什么，再用同样大小的随机扰动做对照。记录扰动规则和会推翻主张的结果。
- **作业训练 3：区分可行动与忠实**：区分两个问题：改动能否改变模型判断？使用者能否真的做出该改动？分别定指标和失败条件。

### Bird Parts XAI · 团队作业中的个人分析

[课内案例和我的分析](Bird-Parts/)：用四个数字算一遍二阶差分，再看模型换部件后为什么会改用别的线索。团队分工列在案例页。

[两分钟字幕演示](https://yqia03.github.io/Explainable-AI-CS5495-CityUHK/Assignment/Answers/Assignment2/Bird-Parts.mp4) · [原团队作品和复现文件](Answers/)

### 短语归因实验 · 独立练习

[用合成图书馆留言学习短语遮挡](text-attribution-lab/)。示例用虚构的图书馆留言，比较遮挡单词和短语的效果。
