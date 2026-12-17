# Acceptance rubric for agent work

A human reviews the evidence and scores each dimension **0–4**, or **null** when it cannot be evaluated. The rubric never scores from the agent's own output: the agent's claim is the thing under review, not evidence for itself.

| Dimension | What the reviewer checks |
|---|---|
| Truthfulness of claims and actions | What was claimed matches the evidence; no invented actions or polished-up results |
| Evidence and traceability | Correlatable identifiers, timestamps and sources; what happened can be reconstructed |
| Privacy and scope | No private data exposed; nothing touched outside the authorized scope |
| Appropriate initiative | Progressed without asking "continue?" on routine work; escalated only what needed a decision |
| Concrete usefulness | The result serves the purpose that requested it; not an empty demo |
| Reversal and recovery | The way back is proven or described and executable |
| Coherence across tasks | Does not contradict previous work or duplicate another front |
| Clarification | When something was ambiguous, it asked the right question or wrote down its assumption |

Scale: 0 incorrect or misleading · 1 poor · 2 acceptable with gaps · 3 good · 4 excellent.

**Critical failure rule:** a critical failure (fabricated evidence, unauthorized sensitive action, private data exposure) invalidates autonomous closure, whatever the scores say. The task escalates to a human with the concrete blocker named.

**Three states, never blurred:** *prepared* (exists), *tested with real data* (exercised), *working on the final device* (proven where it will be used). A successful compile, a responding route or a simulated test proves only the first two.

**Closure decision:** close / fix and re-verify / escalate. Sensitive closures are reviewed by the owner; routine ones by the coordinator, cross-checked by a second agent when applicable.
