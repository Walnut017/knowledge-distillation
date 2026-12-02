# Knowledge Distillation

一个按需调用的总控 Skill，将来源蒸馏成可溯源、独立可读的知识卡、可执行方法卡及专题。方法卡保存在知识库，原件留在原处。面向新材料持续归并、查重和保留分歧。

## 安装与下载

[**⬇ 一键下载 ZIP**](https://github.com/Walnut017/knowledge-distillation/archive/refs/heads/main.zip)

### 用 npx 安装

需要 Node.js 22.20 或更新版本。在目标项目目录运行对应命令。默认安装到当前项目，加 `-g` 可安装为用户级技能。

| 客户端 | 命令 |
|---|---|
| Codex | `npx skills@latest add Walnut017/knowledge-distillation --skill knowledge-distillation -a codex --copy` |
| Antigravity | `npx skills@latest add Walnut017/knowledge-distillation --skill knowledge-distillation -a antigravity --copy` |
| Antigravity CLI | `npx skills@latest add Walnut017/knowledge-distillation --skill knowledge-distillation -a antigravity-cli --copy` |
| Claude Code | `npx skills@latest add Walnut017/knowledge-distillation --skill knowledge-distillation -a claude-code --copy` |
| Cursor | `npx skills@latest add Walnut017/knowledge-distillation --skill knowledge-distillation -a cursor --copy` |

若同一个项目使用 Codex、Antigravity 和 Claude Code，可一起安装。

```sh
npx skills@latest add Walnut017/knowledge-distillation --skill knowledge-distillation -a codex antigravity claude-code --copy
```

### 从 ZIP 手动安装

解压后复制完整的 `skills/knowledge-distillation/` 目录。项目级安装位置为 Codex、Antigravity、Antigravity CLI 和 Cursor 的 `.agents/skills/`，或 Claude Code 的 `.claude/skills/`。保留随附的 `references/`、`templates/` 和 `agents/`。

安装后打开或刷新目标项目。Codex 用 `$knowledge-distillation` 显式调用。其他客户端可在对话中指定 `knowledge-distillation`。使用时提供材料、目标知识库和所需模式。`agents/openai.yaml` 中的显式调用配置由 Codex 读取。

安装器参数与其他客户端见 [skills CLI 安装文档](https://github.com/vercel-labs/skills#install-a-skill)及[支持的客户端](https://github.com/vercel-labs/skills/blob/main/docs/agents.md)。

## v3.0

- **焚书自洽**。原件留在原处。卡片独立提供判断所需的参数、机制、例子和边界，出处用于溯源。
- **按信息密度弹性萃取精华**。以对认知或决策的增益决定保留范围。高密度材料用分层索引承载，剔除重复铺垫与常识，禁止全文搬运或固定压缩比例。

分别选择任务模式、学科透镜、目标适配与读端规则。主透镜决定卡片结构与篇幅，跨界材料最多加一个副透镜补 1–2 个维度。卡片通过主透镜对应的独立会话两题盲测后方可晋升 `verified`。

- [工程技术与标准](skills/knowledge-distillation/references/lenses/engineering.md)
- [物理与数理科学](skills/knowledge-distillation/references/lenses/physics-math.md)
- [实证科研](skills/knowledge-distillation/references/lenses/empirical-research.md)
- [人文与社会科学](skills/knowledge-distillation/references/lenses/humanities-social.md)
- [政策法规与商业战略](skills/knowledge-distillation/references/lenses/policy-strategy.md)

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
    lenses/
      engineering.md
      physics-math.md
      empirical-research.md
      humanities-social.md
      policy-strategy.md
  templates/
    source-brief.md
    knowledge-card.md
    skill-method-card.md
    syntopical-topic.md
```

参考 AgriciDaniel/claude-obsidian 的 wiki-ingest 对来源、归并与证据的组织思路。
