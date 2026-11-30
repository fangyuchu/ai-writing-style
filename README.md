# AI Writing Style

整合中英文开源编辑规则，持续记录个人反感的表达、使用场景和改写偏好。可用于写作、审稿、润色，也保留每条上游规则的来源与固定版本。

## 已收录的内容

| 上游项目 | 本地内容 | 用途 |
| --- | --- | --- |
| [blader/humanizer](https://github.com/blader/humanizer) | [英文规则](upstream/humanizer-en/SKILL.md) | 句式、铺垫、收尾、词汇与结构 |
| [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh) | [中文规则](upstream/humanizer-zh/SKILL.md) | 中文改稿与信息保留 |
| [ruodou233/de-ai-taste](https://github.com/ruodou233/de-ai-taste) | [完整信号库](upstream/de-ai-taste/references/ai-taste-signals.md) | 具体模式、判断条件与误判边界 |
| [AIScientists-Dev/academic-humanizer](https://github.com/AIScientists-Dev/academic-humanizer) | [学术规则](upstream/academic-humanizer/SKILL.md)和[案例](upstream/academic-humanizer/examples/before-after.md) | 技术与学术材料的证据、术语和语气 |
| [milock/humanizer](https://github.com/milock/humanizer) | [个人档案模板](upstream/voice-humanizer/examples/author-voice.example.md)和[校准方法](upstream/voice-humanizer/references/voice-calibration.md) | 保存个人风格、按样本校准 |

已收录 26 份上游原始文件，含许可证和必要的来源说明。固定提交及文件校验值见 [upstream/manifest.json](upstream/manifest.json)，版权说明见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

## 从哪里开始

| 文件 | 用途 |
| --- | --- |
| [SKILL.md](SKILL.md) | 写作、审阅、改稿与新增偏好的统一入口，按需读取上游规则 |
| [整合规则](references/整合规则.md) | 18 类规则的来源映射、重复合并与冲突处理 |
| [AI 味表达登记簿](AI味表达登记簿.md) | 用户明确反馈的表达和变更记录 |
| [个人文风档案](个人文风档案.md) | 作者样本、认可的习惯和适用文体 |
| [技术与学术写作](references/技术与学术写作.md) | 证据、术语、完成状态和结论强度 |
| [原调研指南](中英文写作去AI味指南.md) | 网络研究与讨论、改写示例和可复制的提示词 |
| [AGENTS.md](AGENTS.md) | 本项目的写作要求与自动登记约定 |

## 日常使用

在 Codex 中打开本项目目录，按 `AGENTS.md` 和 `SKILL.md` 使用本地规则。上游文件已在仓库中，日常使用不需要联网读取。

可以直接提出任务：

> “先把这笔账算清楚”有 AI 味，以后少用，登记一下。

> 按项目里的规则审阅这份技术报告，只指出有实际影响的问题。

> 直接改这段英文，保留全部事实、条件和技术术语。

> 这是我认可的写作样本，保存适用场景，以后写周报时参考。

新增偏好保留用户原话；助手归纳的近似表达和编辑建议分别标注。同一表达的后续反馈补入原条目。当前已有三条初始反馈，具体以登记簿为准。

用户当前要求、编辑范围、事实准确性和有效的个人偏好决定成稿；上游通用规则按上下文使用。破折号配额、强制草稿报告等分歧已在整合规则中说明，不将全部上游流程叠加执行。

## 在其他项目中使用

让其他项目的 `AGENTS.md` 引用本项目 `SKILL.md`，即可按同一入口读取规则和个人偏好。也可以把整份仓库作为一个自包含的 skill 包使用；本次未安装到任何全局技能目录。

跨设备使用时，克隆私有仓库后按实际位置修改本地引用。上游快照的更新方法见 [upstream/README.md](upstream/README.md)。
