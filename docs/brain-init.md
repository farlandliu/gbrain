# Brain 仓库与 Agent 仓库初始化指南

## 双仓库架构

GBrain 采用双仓库架构，将 **世界知识**（brain 仓库）与 **agent 行为**（agent 仓库）分离：

| 仓库 | 职责 | 被 gbrain 索引 | 可替换性 |
|---|---|---|---|
| Brain 仓库 | 存储知识（人物、公司、会议、想法等） | 是 | 换 agent 时保留 |
| Agent 仓库 | 存储行为（技能、配置、cron、身份等） | 否 | 换知识工具时保留 |

**判断标准：** "如果换一个 AI agent，这个文件会带走吗？" 会 → agent 仓库；不会 → brain 仓库。

---

## 1. 初始化 Brain 仓库

Brain 仓库是 gbrain 索引和搜索的知识库。

```bash
# 在当前目录初始化（默认 PGLite，零配置）
gbrain init

# 手动指定 brain 仓库路径
gbrain config set sync.repo_path /path/to/brain

# 导入现有目录作为 brain 仓库
gbrain import /path/to/brain
```

`gbrain init` 会：
- 初始化嵌入式 PGLite 数据库（或引导配置 Supabase + pgvector）
- 将 `sync.repo_path` 设置为当前目录
- 安装默认模板文件（SOUL.md、USER.md 等）
- 打印 soul-audit 和 retrieval-reflex 的提示信息

---

## 2. 初始化 Agent 仓库

Agent 仓库是你运行 AI agent 的工作目录，**不需要通过 `gbrain init` 配置**。手动创建一个独立的 git 仓库即可：

```bash
mkdir ~/myagent && cd ~/myagent
git init
```

典型目录结构：

```
agent-repo/
├── AGENTS.md              # Agent 身份 + 运行规则
├── SOUL.md                # 人格、语气、价值观
├── USER.md                # 用户偏好 + 上下文
├── HEARTBEAT.md           # 日常运行流程
├── skills/                # 技能文件（SKILL.md）
│   └── retrieval-reflex/
│       └── SKILL.md
├── cron/                  # 定时任务
│   └── jobs.json
└── tasks/                 # 当前任务列表
    └── current.md
```

---

## 3. 关联两个仓库

通过 `gbrain integrations install` 将 gbrain 的策略技能安装到 agent 仓库：

```bash
gbrain integrations install retrieval-reflex --target /path/to/agent-repo
```

该命令会：
1. 将 `SKILL.md` 复制到 `<agent-repo>/skills/retrieval-reflex/SKILL.md`
2. 在 `<agent-repo>/RESOLVER.md` 或 `AGENTS.md` 中追加路由规则
3. 写入 `.gbrain-source.json` 用于版本追踪

---

## 4. 自定义 Agent 身份

```bash
gbrain soul-audit
```

通过 6 个阶段的交互式问答生成 4 个身份文件：

| 阶段 | 生成文件 | 内容 |
|---|---|---|
| 身份访谈 | SOUL.md | agent 的身份定义 |
| 风格校准 | SOUL.md | 沟通风格和语气 |
| 使命映射 | SOUL.md | 核心目标和运行原则 |
| 用户画像 | USER.md | 用户角色、项目、偏好 |
| 权限边界 | ACCESS_POLICY.md | 多级访问控制 |
| 运行节奏 | HEARTBEAT.md | 日常/周度运维流程 |

跳过 soul-audit 会使用默认占位模板。

---

## 5. 典型双仓库布局

```
~/myagent/                ← Agent 仓库（行为）
├── AGENTS.md
├── SOUL.md
├── skills/
│   └── retrieval-reflex/
│       └── SKILL.md
└── cron/

~/myagent-brain/          ← Brain 仓库（知识）
├── people/
├── companies/
├── meetings/
├── originals/
└── ideas/
```

---

## 6. 核心规则

- **永远不要将知识写入 agent 仓库。** 人物、公司、想法、会议等必须写入 brain 仓库。
- **不要索引 agent 仓库。** `gbrain sync` 只应针对 brain 仓库运行。
- **Brain 是永久记录，agent 仓库是可替换的。** 换 agent 框架时，brain 完整保留。
