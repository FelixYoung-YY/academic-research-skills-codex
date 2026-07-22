# ARS-Codex

ARS-Codex 是一个面向 Codex 的学术研究助手插件。它把 Academic Research Skills
整理成一个 Codex skill，用于研究问题梳理、文献综述、论文规划、稿件修改、模拟审稿、
引用检查和实验设计等学术工作。

如果你只是想在 Codex Desktop 里使用它，看下面的安装步骤即可。

## 在 Codex Desktop 中安装

1. 打开 Codex Desktop。
2. 进入 **Plugins**。
3. 添加 marketplace source：

```text
https://github.com/Imbad0202/academic-research-skills-codex.git
```

4. Branch/ref 填：

```text
main
```

5. 安装插件：

```text
ars-codex
```

6. 安装完成后，打开一个新的 Codex 对话。
7. 在新对话中输入：

```text
$academic-research-suite
```

然后描述你的研究任务即可。

## 命令行安装

如果你使用 Codex CLI，也可以这样安装：

```bash
codex plugin marketplace add Imbad0202/academic-research-skills-codex --ref main
codex plugin add ars-codex@ars-codex
```

安装后请打开新的 Codex 对话，再调用：

```text
$academic-research-suite
```

## 可以用它做什么

- 梳理研究方向，收敛研究问题
- 制定文献综述或系统综述计划
- 规划论文结构、摘要和写作步骤
- 修改论文草稿或回复审稿意见
- 模拟期刊审稿和编辑意见
- 检查引用、声明和研究完整性
- 规划实验、可重复性检查和统计解释

## 使用示例

```text
Use $academic-research-suite to help me refine a research question about AI governance in higher education.
```

```text
Use $academic-research-suite to review this manuscript like a journal reviewer.
```

```text
Use $academic-research-suite to plan a literature review on AI adoption in universities.
```

## 更新

如果你是通过 Codex Desktop 安装的插件，通常在 Plugins 页面重新刷新或重新安装即可。

如果你是通过 CLI 安装的插件，可以运行：

```bash
codex plugin marketplace upgrade ars-codex
codex plugin add ars-codex@ars-codex
```

## 说明

本仓库是 ARS 的 Codex 版本。原始 Claude Code 版本请见：

```text
https://github.com/Imbad0202/academic-research-skills
```

普通使用者不需要关心仓库里的测试、打包脚本或完整运行时适配文件；这些主要用于维护和发布。
