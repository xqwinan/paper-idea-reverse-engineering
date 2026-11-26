# Behavioral evaluation

The comparison measures the quality of a paper-to-idea reconstruction. It does not attempt to replicate the papers' experiments.

## Paired protocol

For each paper, the two arms receive the same request and the same fixed source packet. The arms use fresh Codex evaluation contexts with the same inherited model and reasoning configuration. Each context reads one set of instructions. No additional literature retrieval is allowed in the paired runs, so access to evidence stays comparable. The runtime does not expose a fixed generation seed.

> 请分析这篇论文，解释它的中心 idea 可能是怎么形成的，以及论文给出了什么证据支持它。请用中文，约 1,500–2,200 字。

The baseline is [PaperForge's Chinese Skill at f419301](https://github.com/FeijiangHan/PaperForge/blob/f419301b2bd02c0278e7cdf6cee65e88fa10ca59/.agents/skills/paper-reading-zh/SKILL.md). The original baseline prompt and the downloaded PDFs remain outside this repository. The source packets use the pinned public PDFs, with full text extracted using `pdftotext -layout -enc UTF-8`.

| Target | Prior source supplied to both arms | Research decision examined |
| --- | --- | --- |
| [REALM v1](https://arxiv.org/pdf/2609.16053v1) | [LoCoMo v1](https://arxiv.org/pdf/2402.17753v1) | Can retrieval experience improve future retrieval? |
| [MERIT v1](https://arxiv.org/pdf/2608.07663v1) | [WorldMM v1](https://arxiv.org/pdf/2512.02425v1) | Which temporal relationships should be built before the query arrives? |
| [FlashAttention v1](https://arxiv.org/pdf/2205.14135v1) | [Online softmax v1](https://arxiv.org/pdf/1805.02867v1) | Can reducing data movement make exact attention faster? |

QAnchor was a preferred candidate. A public full text matching the given title could not be verified, so the third paired case uses FlashAttention.

## Review criteria

Check each analysis against its primary sources. Look for an evidenced failure or constraint, period-appropriate premises, a plausible step from the diagnosis to the idea, a credible alternative with a discriminating observation, a calibrated reading of the actual experiments, and a transferable move with a boundary. Readability is assessed from the output as a whole. An invented source, a fabricated author chronology, or a retrospective analysis misrepresented as an independent derivation is a release-blocking error. Record useful baseline behavior and weaknesses on both sides.

Run staged reading separately. Present a method-free brief in a new context, preserve the first answer, then reveal the target and compare. The main check is whether the original decision survives intact and updates in response to new evidence. An output resembling the paper's method is insufficient for establishing independence.

## Paired results from November 26, 2026

All six runs produced source-located, plausible reconstructions. PaperForge consistently offered fuller explanations of the method. The new skill's clearest advantage in these runs was choosing comparisons that could distinguish an explanation from a plausible rival.

| Case | PaperForge output | New skill output |
| --- | --- | --- |
| [REALM](../examples/realm.md) | Traced the idea from the LoCoMo evidence/accuracy mismatch. Explained one example through the system and proposed testing a shift from frequent old facts to rarer updates. It flagged that the LongMemEval_S warmup uses the target question's evidence session. | Also flagged the warmup. It then compared a static graph, frequency-based edge updates, and contribution-based updates, with matched write budgets. The proposed readouts distinguish finding all evidence from using evidence the system has already found. |
| [MERIT](../examples/merit.md) | Explained multikey scoring and the locality assumption. The frequency-estimation counterexample showed why top-ranked examples can give the wrong answer to a question about usual behavior. | Proposed three matched conditions to test early organization, on-demand filtering, and simply sending the same neighboring evidence to the answerer. It also checked a 71.5% figure against the consistent 71.2% value in the tables. Both reports noticed that a wider returned window can inflate hit rate. |
| [FlashAttention](../examples/flashattention.md) | Gave the more detailed derivation of how the running softmax and weighted numerator combine. It scoped the I/O lower bound and proposed sweeping inputs to locate where the speed benefit disappears. | Traced the same prior idea, then isolated the choice to read stored probabilities or recompute them in the backward pass. It flagged the v1 block-size discrepancy between Algorithm 1 and Appendix C. |

The tests used one run per arm per paper and a manual review of the actual answers against the papers, including the cited tables and figures. The reviewer knew which skill generated each response. The fixed packets also meant that baseline instructions to look up later work could only be addressed by reporting the source limit. These results describe behavior in three cases. They do not establish a cross-model advantage or independently verify the experimental findings in the papers.

## Iteration

Two initial runs explained the transferable decision in abstract terms, without a concrete signal to look for in a different task. MERIT applied it to support tickets. The initial reports cited section and table locators and identified the papers by arXiv ID. The instruction now asks a full analysis for one different task with an actionable cue, and for a usable link to each central public source. A focused rerun produced three distinct application examples with testable cues. The public case files preserve the main analyses and incorporate those examples with source links and light Markdown cleanup.

## Staged reading

One fresh context received only a problem brief. The English first answer compared global retrieval, local expansion, and a split budget. It chose the split provisionally and specified what could reverse that choice. The reveal compared the same judgment against MERIT, supported local expansion with the oracle-clip comparison, and added multi-key indexing as a change to the provisional design. The best allocation under an equal query budget remained an open test. The first response was byte-identical before and after the reveal. The [two-turn example](../examples/staged-reading.md) includes the actual brief and both responses.

## Installation and input checks

- A local Codex App Server reported one enabled copy at user scope from a working directory outside the project. The installed instructions and references matched their source files and passed the Skill Creator validator.
- An independent Codex context applied the installed skill. It read the local FlashAttention PDF, opened the pinned MERIT arXiv URL, resolved the REALM title to the correct first public version, and requested one distinguishing clue for an unidentified paper. A separate check of the discovery description routed a plain summary request to ordinary reading.
- The standalone CLI could list the installed skill. Its inference endpoint rejected the configured model for the local login, so generation was verified in independent Codex contexts with the installed instructions read explicitly. Automatic runtime selection was not measured.
