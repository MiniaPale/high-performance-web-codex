# high-performance-web-codex

这是一个给 Codex 用的技能包。它的目标很直接：写网站时，别只把页面做出来，还要让它快、顺、稳、好维护。

这个 skill 的来源有两部分：

- 方法来自 [`kangarooking/cangjie-skill`](https://github.com/kangarooking/cangjie-skill)：先抽取框架、原则、案例、反例和术语，再做验证和压缩。
- 内容来自本地蒸馏的一组编程书：`Web性能权威指南`、`高性能JavaScript编程`、`JavaScript高级程序设计`、`重构`、`Software Engineering at Google`、`数据密集型应用系统设计`、`凤凰架构`、`流畅的Python` 和 `Effective Python`。

它主要帮 Codex 在这些场景里做判断：

- 写前端页面、Web App、后台管理界面、仪表盘、落地页
- 优化加载速度、交互卡顿、渲染、缓存、接口请求
- 设计 API-backed UI 的数据加载、失败恢复和一致性
- 重构网站代码，同时保持行为稳定
- 做 code review，优先抓性能、可访问性、数据风险和过度设计

## 怎么用

把这个目录放到 Codex 的 skills 目录里，或用软链接：

```bash
ln -s /path/to/high-performance-web-codex ~/.codex/skills/high-performance-web-codex
```

之后只要任务和网站、前端、Web 性能、交互体验、缓存、渲染、数据加载、代码整洁有关，Codex 就应该触发它。

## 里面有什么

- `SKILL.md`：触发条件和执行流程。
- `references/playbook.md`：真正写代码时先看的规则。
- `references/source-techniques.md`：按每本书整理出来的核心技巧。
- `references/distillation.md`：蒸馏过程、取舍和限制。
- `test-prompts.json`：用来检查这个 skill 该不该被触发的测试提示词。

## 限制

不是每本书都被逐字人工精读。能抽取文本的书做了机器读取和跨书蒸馏；其中 `Effective Python` 这份 EPUB 基本是图片页，当前只提取到目录级信息，所以它的贡献被限制在 Pythonic 清晰性这类可交叉验证的原则上。

这个 skill 也不会替代实际测量。它会要求 Codex 在性能问题里说清楚预算、瓶颈和验证方式，而不是只写“已优化”。
