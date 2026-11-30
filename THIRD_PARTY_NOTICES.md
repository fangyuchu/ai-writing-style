# 第三方内容与来源说明

导入日期：2026-11-30。以下上游文档作为有版本记录的参考收录；本项目的整合规则、技术写作参考、个人档案与 skill 入口在这些资料基础上选择、归并或改编。

## 来源清单

| 项目 | 固定版本 | 收录用途 | 许可证原文 |
| --- | --- | --- | --- |
| [blader/humanizer](https://github.com/blader/humanizer) | [a32f24407364](https://github.com/blader/humanizer/tree/a32f24407364c74c812b43c15926d638bee1e072) | 英文句式、结构和词汇规则 | [LICENSE](upstream/humanizer-en/LICENSE) |
| [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh) | [f4518a8eab97](https://github.com/op7418/Humanizer-zh/tree/f4518a8eab97b8bfebc66a89d34320a89bef6930) | 中文编辑规则、信息保留边界与示例 | [LICENSE](upstream/humanizer-zh/LICENSE) |
| [ruodou233/de-ai-taste](https://github.com/ruodou233/de-ai-taste) | [fcd0f79d9ded](https://github.com/ruodou233/de-ai-taste/tree/fcd0f79d9ded07a20a15d58968ef347b56075bab) | 中文信号库、判断条件和误判边界 | [LICENSE](upstream/de-ai-taste/LICENSE) |
| [AIScientists-Dev/academic-humanizer](https://github.com/AIScientists-Dev/academic-humanizer) | [94b88b23703b](https://github.com/AIScientists-Dev/academic-humanizer/tree/94b88b23703bed7df507acae7d6d5876209a0cdf) | 学术证据约束与案例 | [LICENSE](upstream/academic-humanizer/LICENSE) |
| [milock/humanizer](https://github.com/milock/humanizer) | [ec66c203c040](https://github.com/milock/humanizer/tree/ec66c203c0400481819fda9cb17a6f1c7977c975) | 作者档案、声线校准、文体与模式参考 | [LICENSE](upstream/voice-humanizer/LICENSE) |

## 保留的声明

- `upstream/humanizer-en/`：保留 Siqi Chen, 2025 的版权和上游许可文本。
- `upstream/humanizer-zh/`：保留 歸藏, 2026 的版权和上游许可文本。
- `upstream/de-ai-taste/`：保留 ruodou233, 2026 的版权和上游许可文本。
- `upstream/academic-humanizer/`：保留 AIScientists-Dev, 2026 的版权和上游许可文本。
- `upstream/voice-humanizer/`：保留 Humanizer contributors, 2026 的版权和上游许可文本。

milock/humanizer 的 [ATTRIBUTION.md](upstream/voice-humanizer/ATTRIBUTION.md) 同时保留；academic-humanizer 许可证及 README 中的 Humanizer、ARMS 等来源说明保持原文。其 LICENSE 自称 MIT License，但 GitHub API 返回 NOASSERTION；这里保存实际文本，不将其替换成标准模板。

## 导入与改编范围

- `upstream/` 内 manifest 列出的文档保持原始字节，许可证随对应文档保留。
- `references/整合规则.md` 逐项列出来源，并明确本项目未采用或调整的要求。
- `references/技术与学术写作.md` 吸收 academic-humanizer 与 Humanizer-zh 的有关规则。
- `个人文风档案.md` 参考 milock/humanizer 的模板和校准方法。
- 项目入口 `SKILL.md` 使用上述整合结果，并连接用户自己的偏好登记流程。
- 用户反馈登记簿不因导入而增加任何未经用户确认的偏好。

本文件不替代各上游原始许可证，也不为本项目的全部内容另行授予统一许可。快照清单及文件校验值见 [manifest.json](upstream/manifest.json)。
