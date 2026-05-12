# Requirements-Analysis Skill

需求分析与文档生成 Agent 技能，引导用户从模糊想法出发，通过结构化 5 阶段工作流产出可追溯的需求分析文档。

## 灵感来源

本技能的设计灵感来自 [dcuplover/ai-agent-study](https://github.com/dcuplover/ai-agent-study/blob/ebb283bc191d8185abf25f274b6031cc8abec8bc/%E9%9C%80%E6%B1%82%E5%88%86%E6%9E%90AGNETS.md.md) 中的需求分析 Agent 规范。感谢原作者的无私分享。

## 安装

### 方式一：全局安装（推荐）

将技能目录复制到 Claude Code 的全局技能目录：

```bash
cp -r skills/requirements-analysis ~/.claude/skills/requirements-analysis
```

### 方式二：项目级安装

在你的项目根目录下创建技能目录并复制：

```bash
mkdir -p .claude/skills
cp -r skills/requirements-analysis .claude/skills/requirements-analysis
```

### 方式三：软链接

如果你克隆了本仓库，可以用软链接避免重复复制：

```bash
# 全局
ln -s /path/to/this/repo/skills/requirements-analysis ~/.claude/skills/requirements-analysis

# 项目级
mkdir -p .claude/skills
ln -s /path/to/this/repo/skills/requirements-analysis .claude/skills/requirements-analysis
```

安装完成后，在 Claude Code 中触发以下关键词即可使用：

- 创建需求 / 需求分析 / 需求澄清 / 需求文档
- PRD / 新建项目 / 开始需求分析

## 文件说明

```
skills/requirements-analysis/
├── SKILL.md           # 主技能文件 - 核心规则、编号体系、5 阶段工作流
├── templates.md       # 文档模板集 - 各阶段完整 Markdown 模板
└── review-rules.md    # 审核规则 - 审核维度、专项检查项、报告模板
```

## License

MIT
