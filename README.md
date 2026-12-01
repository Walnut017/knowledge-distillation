# Knowledge Distillation

一个按需调用的总控 Skill，将来源蒸馏成可溯源、独立可读的知识卡、可执行方法卡及专题。方法卡保存在知识库，原件留在原处。面向新材料持续归并、查重和保留分歧。

## 为读取而写入（Anti-Context-Rot）

用常识减法门禁控制建卡。检索按 L0 根路由、L1 专题导航、L2 精选卡片、L3 冷存来源逐层展开。默认使用 active 和 verified 卡片，保留可追溯的替代关系，并通过记忆整合体检提议归并、归档和索引拆分。

无既有规范时，知识库使用 `sources/`、`knowledge/`、`methods/`、`topics/`、`index.md` 和 `log.md`。方法卡写入 `methods/`。

## 用法

- quick：蒸馏一篇短报告并写入指定知识库。
- deep：逐章蒸馏一本书，记录覆盖和未读缺口。
- syntopical：比较几份报告对同一问题的观点和证据。
- lint：体检已有知识库并列修复建议。

执行前读取目标的已有规则和字段。没有约定时使用内置模板；具备对应连接时可写入 Markdown、Obsidian、Notion 等目标。需要长任务确认时按入口规则处理。

## 文件结构

```text
skills/knowledge-distillation/
  SKILL.md
  agents/openai.yaml
  references/
    distillation-principles.md
    target-adapter-protocol.md
    multi-source-synthesis.md
    verification-and-lint.md
  templates/
    source-brief.md
    knowledge-card.md
    skill-method-card.md
    syntopical-topic.md
```

将 `skills/knowledge-distillation/` 复制到所用智能体支持的技能目录，重启或刷新其会话后按该客户端方式显式调用。Codex 可用 `$knowledge-distillation`。Antigravity、Claude Code、Cursor 的技能发现路径与调用方式取决于其版本及项目设置，按各自客户端设置将完整目录接入，再指定该技能及目标库。Codex 的 `agents/openai.yaml` 设置 `allow_implicit_invocation: false`，如需自动调用可自行改为 true。其他客户端是否遵守此设置取决于客户端。

参考 AgriciDaniel/claude-obsidian 的 wiki-ingest 对来源、归并与证据的组织思路。
