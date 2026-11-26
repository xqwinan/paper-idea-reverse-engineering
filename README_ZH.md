# 论文创意逆向工程

[English](README.md)

一个用论文练习科研创新思维的 Agent Skill。回到研究问题尚未解决的时候，重建当时有哪些线索、哪些解释站得住脚，以及研究者为什么可能沿某条路径提出核心 idea。

## 可以做什么

- 从失败样本、统计异常、现实需求或理论障碍出发，判断问题为何值得研究。
- 找出连接问题和方案的关键假设，在证据允许时提出可行的替代路径。
- 支持两轮阅读练习。第一轮只给问题材料，记录候选方案、当前倾向和会改变判断的观察。第二轮揭晓方法并回看首次判断。对已经读过方法的材料，采用事后重建。
- 审查论文的实验或证明能支持哪些结论，设计一个足以区分竞争解释的最小验证。提炼有适用条件和失效边界的科研思维。
- 按需输出 Markdown 科研思维库条目，或交给已有 AutoResearch 工作流的实验说明。

常规论文精读关注方法全流程、公式和结果。这个 Skill 把篇幅留给影响研究选择的证据、假设和关键转折，技术细节随分析需要展开。

## 安装到 Codex

把带版本标签的 Skill 克隆到用户级目录，在新的 Codex 会话里输入 `$` 即可查找。其他支持 Agent Skills 的宿主可把同名文件夹放入各自的 Skill 目录。运行依赖宿主的文件阅读和检索能力，无需额外安装软件包。

**Windows PowerShell**

```powershell
$skills = Join-Path $HOME '.agents/skills'
New-Item -ItemType Directory -Force -Path $skills | Out-Null
git clone --branch v0.1.0 --single-branch https://github.com/xqwinan/paper-idea-reverse-engineering.git (Join-Path $skills 'paper-idea-reverse-engineering')
```

**macOS 或 Linux**

```sh
mkdir -p "$HOME/.agents/skills"
git clone --branch v0.1.0 --single-branch https://github.com/xqwinan/paper-idea-reverse-engineering.git "$HOME/.agents/skills/paper-idea-reverse-engineering"
```

[Codex Skill 目录](https://developers.openai.com/codex/skills) · [Agent Skills 规范](https://agentskills.io/specification)

## 调用示例

> 用 $paper-idea-reverse-engineering 分析 https://arxiv.org/abs/2608.07663v1。重建作者可能如何决定何时组织视频证据，再设计一个能在这条路线与更简单的备选之间做选择的实验。

> 用 $paper-idea-reverse-engineering 分析我上传的 PDF。指出哪条观察让这个问题值得研究，以及从这条观察走到核心 idea 最缺哪项证据。

想练习分阶段阅读，可以新开会话，只发问题、约束和已有证据。等 Skill 给出候选路径及会改变判断的观察，再提供论文。省略可能暴露答案的标题、摘要和图注。这个流程控制会话里的材料，模型仍可能认出熟悉的工作。

[实际分析案例](examples/) · [评估记录](evaluations/)

## 致谢

PaperForge 对科研直觉、脆弱假设和最小实验的重视启发了本项目。核查的版本未声明复用许可证，本项目的指令与案例为独立编写。[Feijiang Han 的 PaperForge](https://github.com/FeijiangHan/PaperForge/tree/f419301b2bd02c0278e7cdf6cee65e88fa10ca59)

最接近的 ParaSkill 从论文成品重建 idea 形成路径，并为下游科研 agent 提供结构化诊断。本项目增加了揭晓前的判断记录，用竞争解释组织证据审查，并把研究者可复用的思考动作提炼成条目。[ReverseEngineerPaperIdea](https://huggingface.co/datasets/bhxdianzhang/ReverseEngineerPaperIdea)

分阶段练习和诊断性实验分别参考了 Fischhoff 和 Platt 的工作。[事后偏差实验](https://pmc.ncbi.nlm.nih.gov/articles/PMC1743746/) · [强推断方法](https://pubmed.ncbi.nlm.nih.gov/17739513/)

[MIT 许可证](LICENSE)适用于本项目原创内容。引用的论文及其他项目遵循各自的授权条款。
