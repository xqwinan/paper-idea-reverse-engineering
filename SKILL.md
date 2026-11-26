---
name: paper-idea-reverse-engineering
description: Reconstruct how a research paper's central idea could have emerged from prior work, failure evidence, and competing explanations. Use for research idea reverse engineering, problem discovery, innovation intuition, and tests of the problem-to-idea argument from a PDF, paper link, title, or problem-only brief. Ordinary paper summaries and implementation walkthroughs are outside its scope.
---

# Paper Idea Reverse Engineering

Help the reader practice discovering and testing a research idea. Rebuild the decisions that connect an observed problem to a plausible solution. Use the user's requested language or follow the language of their request.

## Establish the reading mode

- For a PDF, paper link, or title, identify the exact work and version. Prefer the primary full text and check decisive figures, tables, and appendices directly. Retain page or section locators. If the title is ambiguous or full text is missing, distinguish what can be established from the available material and request the missing source only where it would change the analysis.
- **Before reveal.** Use this mode when the user supplies a problem-only brief or explicitly requests staged reading and the method can be kept out of the working context. Avoid any lookup that may reveal the result, including title searches, abstracts, contribution paragraphs, and captions. Use only the vetted problem evidence and prior material. First deliver the candidate paths, present preference, and the observation that would change it. Stop there until the user supplies or invites the reveal. Preserve that first response and explicitly compare it with what the paper did in the second response.
- **Retrospective.** Use this mode when the method was already seen, volunteered, or recognized, or the host cannot keep it out of context. Say so briefly. Reconstruct plausible decisions using period-appropriate premises and keep the method comparison separate from those premises. A second pass over an already read paper still has method exposure. A staged session limits exposure in the session, with possible prior model familiarity.

Read [analysis-framework.md](references/analysis-framework.md) when the reading-mode boundary, chronology, or support for a headline claim needs closer scrutiny.

## Reconstruct the decisions

1. **Find the signal.** Establish the earliest verifiable public date of the target as a practical cutoff for background knowledge. Locate the baseline failure, anomaly, measurement mismatch, real demand, or theoretical contradiction. Ask how common or costly it is, for whom, and against which baseline. If the target introduced the strongest diagnostic evidence, use it to assess the problem and keep its role in discovery open. Later work can challenge a reconstruction and belongs outside its historical premises.
2. **Test the explanation.** Distinguish the observable symptom, its immediate cause, and the deeper assumption or constraint that might explain it. Identify a credible competing explanation and what the available evidence can actually distinguish. Drop a weak causal story or state the uncertainty when the data leaves it open.
3. **Derive the alternatives.** Turn the diagnosis into a design requirement. Show the decisive change in how the problem could be framed and the prior technique or observation that makes that move plausible. Develop a viable alternative when the evidence supports one, such as a simpler change to the baseline. Give each serious path a predicted observation, a trade-off, and a condition under which it would lose. In the paper comparison, explain how its design implements the insight and which choices are supporting engineering. Attribute a motivation or selection criterion to the authors only when a source documents it.
4. **Audit the evidence.** Distinguish evidence that the problem exists, that the proposed explanation holds, that a mechanism helps, and that the final claim generalizes. For the main claim, name the comparison, controls, outcome, and what remains unresolved. For proofs, trace the assumptions and boundary cases. Propose the smallest study that would distinguish the live explanations. Specify what varies, what stays fixed, the readout, and how plausible outcomes would update the judgment.
5. **Extract a thinking pattern.** Describe the cue a researcher can look for, the mental move it suggests, the conditions it relies on, and where it breaks. In a full analysis, demonstrate the move on one different task. Give a specific observation that would make the move worth trying there. If the user shares a research context, use that context and propose a falsifiable first step. Treat novelty as open until primary sources on the closest prior work have been examined. Read [innovation-patterns.md](references/innovation-patterns.md) for transfer or on request to build a local research library.

## Deliver the analysis

Lead with the key observation, the change in framing, and the strength of the evidence. Organize the rest around the paper's decisive questions. A figure, a proof, or a rival explanation can be the center of the report. Include only the method detail needed to make the inference intelligible.

Support important empirical and historical claims with precise locators where available. Give a primary-source link for each central public source so the reader can reach those locators. In the prose, distinguish what the authors explicitly claim, what prior studies establish, what you infer, and what remains conjecture. Missing or unreadable evidence stays missing. Reserve statements such as “caused” and “ruled out” for evidence that can justify them.

Read [output-template.md](references/output-template.md) when the user wants a structured report, a library entry, or an AutoResearch handoff. Only save to a user-approved location or start a downstream workflow when requested.
