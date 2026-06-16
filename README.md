# Hi, I'm eggyShrimp 👋

TypeScript / React Native 开发者。关注 AI Agent 基础设施和涌现式模拟世界。

---

## 🗺️ [generative-mud-world](https://github.com/eggyShrimp/generative-mud-world)

一个**活的模拟世界**。NPC 有记忆、有性格、会演化——不需要预设剧本，世界自己生长。

**LLM 只管生成，不管决策。** 所有决策权在纯代码规则引擎。LLM 只回答一个问题："如果演化发生，它可以演化成什么？"

**数据与代码硬分离。** 26 个 ContentPool 字段（YAML）承载全部游戏内容——职业表、日程表、名字池、战斗公式参数。引擎代码中禁止硬编码游戏数据。LLM 生成的突变写入 ContentPool，规则引擎负责裁决和应用。

**当前可玩内容：** NPC 日常作息、需求系统（饥饿/安全/社交/成就/休息）、100+ 性格维度、关系图谱（±100）、社交涟漪传播、战斗系统（ATK/DEF/SPD/暴击）、任务生命周期、记忆压缩、路径寻路（BFS/A*）、章回体日报/游记。

[TypeScript · Node.js · Bun · Solid.js · TUI · ⭐ 6]

---

## 🛠️ [pearl](https://github.com/eggyShrimp/pearl) + [matcha](https://github.com/eggyShrimp/matcha) → Obsidian Agent 记忆回路

三件工具把 Obsidian vault 变成了 AI Agent 的长期工作记忆：

```
                  ┌──────────────────────────────┐
                  │         supervisor            │
                  │  监督 Agent 工作过程，捕获    │
                  │  决策逻辑 & 失败教训          │
                  └──────────┬───────────────────┘
                             │  "刚才发生了什么？"
              ┌──────────────┼──────────────┐
              ▼              │               ▼
    ┌─────────────┐          │     ┌─────────────┐
    │   matcha    │          │     │    pearl     │
    │  写入 +     │          │     │  语义搜索 +  │
    │  编译       │          │     │  MCP Server  │
    │  raw→wiki   │          │     │  检索上下文  │
    └──────┬──────┘          │     └──────┬──────┘
           │                 │            │
           ▼                 │            │
    ┌──────────┐             │  ┌─────────────────┐
    │  vault   │─────────────┘  │ 下次会话注入历史 │
    │ raw/wiki │                │ 上下文 & 经验    │
    └──────────┘                └─────────────────┘
```

- **[pearl](https://github.com/eggyShrimp/pearl)**：本地优先的混合搜索（向量 + 全文），面向 Markdown vault。CLI + MCP Server 双模式，Agent 在做决策前可以先搜索你的历史笔记。
- **[matcha](https://github.com/eggyShrimp/matcha)**：vault 统一写入入口。接受任意来源的内容（supervisor 会话、网页剪藏、飞书消息），格式化 frontmatter 后原子写入。同时负责将 raw 素材编译为结构化 wiki 页面。
- **supervisor**：跨 Agent 的工作监督层。旁观编码 Agent 的工作过程，检测范围蔓延和未验证结论，把可复用经验通过 matcha 沉淀到 vault 中。_（个人工具，暂未开源）_

三件工具组成闭环：Agent 工作 → supervisor 捕获经验 → matcha 写入 vault → pearl 索引并检索 → 下次会话注入上下文。Agent 可以在跨会话中持续学习和改进。

---

🔗 [@MoShian90s](https://x.com/MoShian90s) on X
