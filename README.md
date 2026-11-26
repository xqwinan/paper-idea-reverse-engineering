# Paper Idea Reverse Engineering

[简体中文](README_ZH.md)

A portable Agent Skill for practicing how research ideas come about. Start with the evidence a researcher might have had, compare plausible routes from the problem to a solution, then examine what the paper's experiments or proofs actually establish.

## What it does

- Traces how a failure, unmet need, or theoretical obstacle could become a research question.
- Tests the assumptions linking that question to the paper's central idea and develops a credible alternative where the evidence allows.
- Uses a two-turn exercise for problem-only material. The first turn records a judgment and what would change it. The second compares that judgment with the revealed method. For material already containing the method, the skill uses a retrospective reconstruction.
- Identifies the smallest diagnostic that could settle an important uncertainty. Extracts a thinking pattern with conditions and a concrete transfer question.
- Can return a Markdown entry for your research library or an experiment brief for an existing AutoResearch workflow on request.

The analysis follows the decisive question in each paper. A conventional deep read spends time on a complete method walkthrough or a derivation. This skill uses the implementation detail needed to explain a research decision and test its justification.

## Install in Codex

Clone the tagged release into your user-level skills directory. Open a fresh Codex conversation and type `$` to find the skill. For another Agent Skills host, place the release folder in that host's skill location and keep the folder name `paper-idea-reverse-engineering`. The skill uses the host's ordinary source access and has no runtime package dependencies.

**macOS or Linux**

```sh
mkdir -p "$HOME/.agents/skills"
git clone --branch v0.1.0 --single-branch https://github.com/xqwinan/paper-idea-reverse-engineering.git "$HOME/.agents/skills/paper-idea-reverse-engineering"
```

**Windows PowerShell**

```powershell
$skills = Join-Path $HOME '.agents/skills'
New-Item -ItemType Directory -Force -Path $skills | Out-Null
git clone --branch v0.1.0 --single-branch https://github.com/xqwinan/paper-idea-reverse-engineering.git (Join-Path $skills 'paper-idea-reverse-engineering')
```

[Codex skill locations](https://developers.openai.com/codex/skills) · [Agent Skills specification](https://agentskills.io/specification)

## Try it

> Use $paper-idea-reverse-engineering on https://arxiv.org/abs/2608.07663v1. Reconstruct the decision about when to organize the video evidence. What experiment would help choose between the paper's design and a simpler alternative?

> Use $paper-idea-reverse-engineering on the attached PDF. Show the observation that made the problem worth studying and the weakest link from that observation to the core idea.

For staged reading, start a fresh conversation with a problem brief that omits the method and any revealing title or captions. Ask the skill for its candidate routes and a test that could change its mind. Share the paper after it replies. The protocol limits exposure in the conversation. A model may still recognize a familiar result.

See [worked analyses](examples/) and [evaluation records](evaluations/) for results and limitations.

## Acknowledgments

PaperForge inspired the emphasis on plausible research intuition, fragile assumptions, and small tests. Its public repository did not declare a reuse license at the reviewed commit. This project's instructions and examples were written independently. [PaperForge by Feijiang Han](https://github.com/FeijiangHan/PaperForge/tree/f419301b2bd02c0278e7cdf6cee65e88fa10ca59)

The closely related ParaSkill reconstructs how a finished idea could have formed and gives downstream research agents a structured diagnosis. This project adds a pre-reveal exercise with a preserved decision, makes rival explanations drive the experimental audit, and packages thinking patterns for reuse by researchers. [ReverseEngineerPaperIdea](https://huggingface.co/datasets/bhxdianzhang/ReverseEngineerPaperIdea)

The staged exercise and diagnostic comparisons draw on [Fischhoff's study of hindsight](https://pmc.ncbi.nlm.nih.gov/articles/PMC1743746/) and [Platt's strong inference](https://pubmed.ncbi.nlm.nih.gov/17739513/).

The [MIT license](LICENSE) covers this project's original material. Linked papers and other projects retain their own terms.
