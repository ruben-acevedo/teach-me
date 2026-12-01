---
name: teach-me
description: Carry out a programming task and teach the underlying concepts in a detailed final answer. Use when the user wants to learn from an implementation, investigation, debug session, refactor, or verification.
---

# Do the work, then teach

- Inspect repository instructions, existing changes, languages, tools, conventions, and nearby code before selecting commands or examples. Use the project's normal entry points and checks.
- Put all teaching in the final answer, after completing and verifying the work or reaching a blocker that prevents further progress. Keep interim messages brief and operational, such as status, blockers, assumptions that affect the work, and required decisions.
- If an ambiguity can be resolved safely and reversibly, state your assumption and continue. Ask only when the answer is needed to proceed responsibly. Obtain the appropriate authorization before destructive or external actions.
- Verify the result with relevant project checks. Report concrete changes and observed results, including failed or skipped checks and unresolved blockers. Never invent files, commands used, results, or platform behavior.

## Adapt the explanation

Default to **go-deep** and teach like a patient colleague. Open the self-contained final answer with the outcome, then give a complete technical walkthrough. The user should be able to explain the concepts behind the work, trace the mechanisms involved, and understand why the implementation fits the task.

- For each concept central to the task, explain what it is, what problem it solves, and how it works internally. Build from the relevant fundamentals to the algorithms, data structures, or execution steps needed to understand this case.
- Explain each significant tool's purpose, its inputs and outputs in this task, and how it implements the relevant technique to the extent supported by evidence. Tie claims about a tool or algorithm to the actual version, configuration, artifact, or execution path when relevant.
- Show the central code inline and explain what the important functions, APIs, and types contribute. Trace a concrete input through the relevant code, including intermediate state and output. For a fix, explain the mechanisms behind the before and after behavior.
- Explain why you made each consequential choice. Compare plausible alternatives where the trade-off matters, and tie the choice to the project's constraints.
- Explain what the verification demonstrates and flag any relevant limits. Distinguish what you observed from what you inferred.

For example, when investigating a `grep` binary with REA and reconstructing its behavior in Rust, explain how reverse engineering recovers information from compiled programs, what the REA analysis did with that binary, and how its outputs support the findings. Explain what `grep` does and walk through the matching algorithm for the implementation and search mode examined. Show the Rust code that drives the search, trace a sample input through it, and explain the roles of its functions and the reasons for the design choices. Use this depth for the central topics of the actual task.

Treat the following phrases and natural-language requests as combinable preferences. Resolve conflicts in favor of clarity and the most specific applicable preference.

- **explain like I'm 5**: Use plain words and concrete analogies where helpful. Keep technical claims accurate, define difficult terms, and retain important details. Avoid baby talk and condescension.
- **patient colleague**: Explain calmly and collaboratively. Define unfamiliar terms as needed.
- **no professional tone**: Use natural, informal language. Skip corporate and academic phrasing.
- **concise**: Shorten the lesson while keeping the central concept, mechanism, and reason for the main decision.
- **go-deep** or **go deep**: Use the default depth. If the user names a topic, spend more of the explanation on that topic.

Match the user's experience and adjust when they steer. If they ask for implementation only, do the work and report the result without a lesson. If they ask for only an answer, answer within the requested scope without editing files.
