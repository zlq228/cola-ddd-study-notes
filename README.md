# COLA / DDD 架构学习笔记、互动训练与 AI 编码规范 Skill

本仓库沉淀个人在深入学习 [Alibaba COLA v5](https://github.com/alibaba/COLA) 与 DDD（领域驱动设计）过程中整理的学习指南、互动闯关训练页、薄弱点清单，以及通用 AI 编程架构守护 Skill（`project-style-guard`）。

> **版权与来源说明**：本仓库仅包含个人原创的学习笔记、互动训练页与 Skill 文档，**不包含** Alibaba COLA 原仓库源码。文档中涉及的源码示例均直接链接至官方仓库 [alibaba/COLA](https://github.com/alibaba/COLA)。

---

## 目录结构

```text
cola-ddd-study-notes/
├── README.md                                        # 仓库导航（本文件）
├── .gitignore                                       # 基础忽略规则
├── docs/
│   ├── COLA-DDD-保姆级学习指南.md                   # COLA v5 分层架构与 DDD 实战指南
│   ├── COLA-DDD-互动学习与测试HTML设计方案.md       # 互动闯关网页设计方案
│   └── COLA-DDD-薄弱点与补题清单.md                 # 高频易错点与针对性补题记录
├── trainer/
│   └── cola-ddd-trainer.html                        # 零依赖离线互动闯关与测验网页
└── skills/
    └── project-style-guard/                         # AI 编程架构与编码规范守护 Skill
        ├── README.md                                # Skill 安装与使用说明
        ├── SKILL.md                                 # Skill 入口定义
        └── references/
            ├── agents-md-template.md                # AGENTS.md 精炼模板
            └── cola-ddd-checklist.md                # COLA / DDD 分层检查表
```

---

## 快速开始

### 1. 阅读学习笔记
- **系统入门**：[COLA-DDD-保姆级学习指南.md](./docs/COLA-DDD-保姆级学习指南.md)
- **易错复盘**：[COLA-DDD-薄弱点与补题清单.md](./docs/COLA-DDD-薄弱点与补题清单.md)
- **训练页设计**：[COLA-DDD-互动学习与测试HTML设计方案.md](./docs/COLA-DDD-互动学习与测试HTML设计方案.md)

### 2. 打开互动闯关训练页
下载或克隆本仓库后，直接用浏览器双击打开 [`trainer/cola-ddd-trainer.html`](./trainer/cola-ddd-trainer.html) 即可离线刷题与闭卷自测（支持闯关学习模式与闭卷测验模式）。

### 3. 安装 `project-style-guard` Skill
将 [`skills/project-style-guard/`](./skills/project-style-guard/) 复制到对应 AI 编程工具的 Skills 目录即可（详见 [Skill README](./skills/project-style-guard/README.md)）：
- 通用项目级：`<your-repo>/.agents/skills/project-style-guard/`
- Claude Code：`<your-repo>/.claude/skills/project-style-guard/` 或 `~/.claude/skills/project-style-guard/`
- Antigravity：`~/.gemini/config/skills/project-style-guard/` 或 `~/.agents/skills/project-style-guard/`
