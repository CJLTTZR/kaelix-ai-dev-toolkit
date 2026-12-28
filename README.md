# AI Delivery Gate | AI 编程交付验收 Skill

**AI 说“已经完成”，先别急着上线。让它拿出证据。**

给 Codex、Claude Code 及支持 Agent Skills 的开发 Agent 使用的证据驱动验收工作流。将原来的三类工具包方向聚焦为一个可复用的 Skill：代码写完后，调用 Skill 按需求检查范围、运行必要验证、整理实际证据并给出交付建议，而不是让 AI 自己打分。

[开始使用 Skill](skills/ai-delivery-gate/SKILL.md) · [报告模板](skills/ai-delivery-gate/assets/acceptance-report.md) · [验证矩阵](skills/ai-delivery-gate/references/verification-matrix.md) · [评测案例](skills/ai-delivery-gate/references/evaluation-cases.md)

## 为什么做这个 Skill？

- AI 改完一个页面，其他页面却坏了。
- 构建成功，实际使用入口仍出错。
- 测试没有运行，交付报告却写着“全部通过”。
- 漂亮的截图被误当成真实可运行的成果。

这些不是靠多写几句“认真检查”就能解决的问题。验收需要明确范围、可观测标准、与当前版本对应的证据以及停止条件。

## 60 秒上手

**1. 下载整个 Skill 文件夹。** 点击本页 Code → Download ZIP，解压后找到 `skills/ai-delivery-gate/`。不要只复制 SKILL.md，报告和案例在同一文件夹内。

**2. 安装到你的项目。** 将整个 `ai-delivery-gate` 目录复制到下列位置之一；已有同名目录先确认版本，不要覆盖其他项目配置。

| Agent | 项目级安装目录 | 调用 |
|---|---|---|
| Codex | `.agents/skills/ai-delivery-gate/` | `$ai-delivery-gate` 或从 Skills 列表选择 |
| Claude Code | `.claude/skills/ai-delivery-gate/` | `/ai-delivery-gate` |
| 其他 Agent | 依客户端 Skill 导入方式安装，或直接提供整个文件夹 | 明确要求读取 SKILL.md 及引用文件 |

也可以把整个目录提供给可访问文件的开发 Agent，并发送以下指令（第一步不是授权它自行安装陌生软件）：

```text
请使用 ai-delivery-gate Skill 验收我当前项目的这次改动。
先识别实际候选版本、需求和不变项，再从真实使用入口运行必要验证并记录证据。
采用 Review 模式，不修改业务代码、测试、依赖或配置，不提交、合并或部署。
最后按模板给出 GO / HOLD / NO-GO；无法实际验证的必需项必须标 BLOCKED。
本次验收目标：[填写任务、关键流程与不可改变的内容]
```

如果希望 Agent 执行授权范围内的整改，明确要求 Fix + Verify 模式；否则只进行审查和验证。

## 它会输出什么？

下面是演示报告（合成示例，不是实际项目测试结果）。

| 验收标准 | 证据 | 状态 |
|---|---|---|
| 商品页面构建 | 本地 build 退出码 0 | PASS |
| 原商品与价格保持一致 | 同一测试快照逐项比对 | PASS |
| 详情入口可操作 | 实际点击后页面异常 | FAIL |
| 移动端视觉 | 尚未打开移动视口 | BLOCKED |

**结论：NO-GO。** 关键入口未通过，不能用构建成功替代功能验收。移动端仍需要实测。

其他可能的结论：**GO**（当前必要检查都实测通过）；**HOLD**（有必要检查尚未验证）；**NO-GO**（确认关键失败或阻断风险）。GO 并不自动授权上线。

## 仓库结构

```
skills/ai-delivery-gate/
├── SKILL.md
├── LICENSE
├── assets/
│   └── acceptance-report.md
└── references/
    ├── verification-matrix.md
    └── evaluation-cases.md
```

## 兼容性、验证与局限

v1.0.0 使用公开 [Agent Skills 规范](https://agentskills.io/specification) 的 Markdown/YAML 目录结构。参考 [Codex 的 Skill 文档](https://developers.openai.com/codex/skills) 与 [Claude Code 的 Skill 文档](https://code.claude.com/docs/en/skills)。不包含执行脚本、额外依赖、密钥、联网遥测或自带 MCP。适用于能够访问项目文件并获得必要测试权限的开发 Agent。

本版是规则与模板的首个发布版本；客户端安装和真实项目中的多模型效果尚未完成系统实测。评测案例可用于复测，不等同于通过报告。实际测试取决于项目环境与 Agent 权限，Skill 不能证明代码没有缺陷，不取代 CI、独立安全审计或人工评审。

## 反馈与许可

欢迎通过 Issue 分享某个真实场景、期望行为、当前错误结果及脱敏后的证据。不要上传私有代码、真实凭据或客户数据。

由 Kaelix Studio 整理，基于 AI 辅助开发中常见的交付与验收问题。采用 [MIT License](LICENSE)，允许使用、修改和再分发，保留许可声明即可。
