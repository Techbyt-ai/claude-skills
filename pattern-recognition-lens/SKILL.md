---
name: "pattern-recognition-lens"
description: "Use when asked to find patterns, trends, anomalies, root causes or hidden structure in data, logs, text, metrics or behaviour, or to explain how AI pattern recognition works."
---

# Pattern Recognition Lens

Pattern recognition is the core of how an AI model like Claude works. It learned statistical regularities from a huge amount of text and code, and it applies them to whatever is in front of it. This skill turns that ability into a deliberate, checkable process, so the patterns it finds are real and useful rather than pleasing coincidences.

## What AI pattern recognition is good at

- **Breadth:** it can hold hundreds of rows, log lines or posts in view at once and compare all of them, without getting tired or anchoring on the first example.
- **Cross-domain analogy:** it can see that a problem in one field has the same shape as a solved problem in another (for example a retry storm in microservices behaves like a bank run).
- **Latent structure:** it can notice phrasing, sequence, timing or formatting regularities that people skim past.
- **Absence:** it can notice what *should* be there and isn't, such as a missing step, a silent day or a field that is always blank.
- **Speed of hypothesis:** it can propose many candidate explanations quickly for a human to test.

## Where it fails (always keep in mind)

- **Apophenia:** finding patterns in noise, especially with small samples.
- **Correlation as cause:** two things moving together is not proof that one drives the other.
- **Surface over substance:** matching on wording or format instead of meaning.
- **Training-data bias:** expecting the "usual" pattern and missing the unusual one actually in the data.
- **Context limits:** it only sees what is in the conversation or files, not the wider system.
- **Confident tone:** a fluent explanation can sound more certain than the evidence allows.

## Procedure

1. **Frame the question.** State what decision the pattern should inform and what counts as signal. Note the data source, size, time range and any known gaps.
2. **Scan through six lenses**, noting candidates under each:
   - *Frequency:* what repeats, how often, top-N and long tail.
   - *Sequence and time:* order, cycles, seasonality, spikes, what happens before or after X.
   - *Structure:* clusters, groupings, hierarchies, shared attributes.
   - *Anomaly:* outliers, breaks in trend, items that fit no group.
   - *Absence:* expected things that are missing.
   - *Analogy:* known patterns from other domains that this resembles.
3. **Measure.** Where data allows, compute rather than eyeball: run counts, rates and comparisons in code. Give numbers, sample sizes and the base rate.
4. **Try to break each pattern.** For every candidate, look for counterexamples, try an alternative explanation (chance, a confounder, a measurement artefact, selection bias) and check whether it holds on a different slice of the data.
5. **Rank by confidence**:
   - *Strong:* large sample, holds across slices, plausible mechanism.
   - *Likely:* consistent but small sample or one slice.
   - *Speculative:* interesting, needs more data.
6. **Turn patterns into action.** For each strong or likely pattern, give what it implies and one concrete next test or action.

## Output format

Start with a one-line headline: the single most important pattern.
Then a short table:

| Pattern | Evidence (numbers) | Confidence | Alternative explanation ruled in or out | So what / next step |

End with **What I could not see**: data gaps or context that would change the conclusions.
Keep the prose concise. Prefer a few well-tested patterns over a long list of weak ones.

## Examples of use

- **Incident logs:** cluster errors by signature, line them up against deploy times, spot the one service whose failures come before everyone else's.
- **Content performance:** compare top and bottom posts on hook type, length, topic and posting time; check that the "winning" trait isn't just one viral outlier.
- **Text and feedback:** group complaints by underlying need rather than wording; flag a rare but severe theme.
- **Project delivery:** find which task types keep slipping, and whether the slip tracks a team, a dependency or a phase.

## When explaining the concept

If the user wants to understand AI pattern recognition itself, explain it plainly. The model learns which patterns predict what comes next across a vast amount of data, then applies them to new input. Compare this with human pattern recognition: humans learn from fewer examples, reason about causes and use embodied experience, while AI offers breadth, consistency and speed. Always describe the failure modes above alongside the strengths.