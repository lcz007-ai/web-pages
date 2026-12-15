# web-pages · 网页发布中枢

所有对外发布的 HTML 页面集中在这一个仓库，由 GitHub Pages 托管，**不再为单个页面单独建仓**。

- 门户页（页面索引）：<https://lcz007-ai.github.io/web-pages/>
- 每个页面一个子目录，访问地址：`https://lcz007-ai.github.io/web-pages/<子目录名>/`

## 目录

| 日期 | 页面 | 说明 |
|------|------|------|
| 2026-12-08 | [上下文污染：成因识别与治理指南](https://lcz007-ai.github.io/web-pages/context-pollution-guide/) | AI Agent 长对话实践 |
| 2026-11-07 | [Agentic AI 攻击面与安全审计指南](https://lcz007-ai.github.io/web-pages/agentic-security-audit-guide/) | 14 类攻击面 + 三方清单对照 |
| 2026-11-04 | [Pi 的设计哲学与技术实现（通俗版）](https://lcz007-ai.github.io/web-pages/pi-design-philosophy/) | 设计哲学解读报告 |
| 2026-11-04 | [从一次真实安全审计学 AI Agent 安全](https://lcz007-ai.github.io/web-pages/ai-agent-security-from-audit/) | AI Agent 安全实战 |
| 2026-11-04 | [AI 安全审计职业方向深度调研报告](https://lcz007-ai.github.io/web-pages/ai-security-audit-report/) | 职业方向调研 |

## 发布新页面流程

1. 本地仓库根目录新建子目录 `<页面名>/`，放入自包含的 `index.html`（CSS/JS 全内联，不引用本地相对资源之外的文件）。
2. **门户 `index.html`**：在 `<main class="grid">` 里按日期倒序加一张卡片（标题、描述、标签、日期）。
3. **本 README**：在上表最上方加一行（日期、页面链接、说明）。
4. 提交并推送 `main`，Pages 自动重新部署，约 1 分钟后生效。

## 历史说明

本仓库由以下 5 个独立页面仓库整合而来（原仓库已改为跳转页并归档，原始历史仍在各归档仓库中）：

- [ai-security-audit-report](https://github.com/lcz007-ai/ai-security-audit-report)
- [ai-agent-security-from-audit](https://github.com/lcz007-ai/ai-agent-security-from-audit)
- [pi-design-philosophy](https://github.com/lcz007-ai/pi-design-philosophy)
- [context-pollution-guide](https://github.com/lcz007-ai/context-pollution-guide)
- [agentic-security-audit-guide](https://github.com/lcz007-ai/agentic-security-audit-guide)
