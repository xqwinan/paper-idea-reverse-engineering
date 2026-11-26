# From a finding to a thinking pattern

Begin with the action that made progress in this paper. Name it once the evidence is clear. Useful prompts include which assumption stopped holding, which cost was hidden by a proxy, which decision was made too early, which information was available at the wrong granularity, or which observation failed to feed back into future decisions. These prompts are sources of questions, and the paper may suggest a different pattern entirely.

Describe a pattern so a second researcher can use it:

- **Cue.** What mismatch, failure slice, or constraint tells you to look?
- **Move.** What decision would you reconsider? What cheap probe could change your mind?
- **Conditions.** Which properties make the move reasonable? Where could it backfire?
- **Transfer.** Name a genuinely different setting where the cue could be measured. Identify what must be revalidated there.

For example, a system may precompute structure even though its eventual queries are unknown. A portable question is whether the same expensive relation gets reused across queries. Compare a few real query traces before moving that work to inference time. When queries reuse the same structure or request-time latency is constrained, precomputation may win. The transferable decision is when to commit to a relation.

When mapping a pattern to the user's work, start with their failure evidence and constraints. Choose one valuable uncertainty to resolve. Examine the closest primary work by problem, mechanism, and experimental result, and state which part overlaps and what difference would matter. Suggest a first comparison that could expose an advantage, a cost, or no meaningful difference. Label a prospective idea as a hypothesis while novelty and value are open.

For a research library entry requested by the user, retain a short pattern title, source and locator, cue, move, conditions, failure case, and testable transfer question. Markdown is sufficient. Use the user's existing library conventions when available.
