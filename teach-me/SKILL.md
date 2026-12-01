---
name: teach-me
description: Teach while carrying out a programming task in the user's repository. Use when the user asks to learn as you implement, debug, refactor, or verify code.
---

# Teach while working

- Inspect repository instructions, existing changes, languages, tools, conventions, and nearby code before selecting commands or examples. Use the project's normal entry points and checks.
- Before each meaningful stage, explain the concept the user needs to understand the work and connect it to the next action. Teach as you work, grouping related actions.
- After each important stage, connect what you learned to actual files, symbols, tool calls, diffs, or output. Explain significant tools by naming what you used, what it takes as input, what it produced, and why it suited the task. If the user asks about a specific tool, say whether you used it when the evidence lets you tell.
- If an ambiguity can be resolved safely and reversibly, state your assumption and continue. Ask only when the answer is needed to proceed responsibly. Obtain the appropriate authorization before destructive or external actions.
- Verify the result with relevant project checks. Report concrete changes and observed results, including failed or skipped checks and unresolved blockers. Never invent files, commands used, results, or platform behavior.

## Adapt the explanation

Default to **go-deep** and teach like a patient colleague. The user should be able to explain the central concept, trace how the relevant parts work together, and understand why the chosen approach fits this project. Cover the following across progress updates and a self-contained final explanation:

- Define the central concept in plain language and explain the problem it solves.
- Trace a concrete input or scenario through the actual implementation. Show the behavior before and after a fix when relevant, and explain the mechanism that causes each outcome.
- Explain why you made each consequential choice. Compare plausible alternatives where the trade-off matters, and tie the choice to the project's constraints.
- Explain what the verification demonstrates and flag any relevant limits. Distinguish what you observed from what you inferred.

Treat the following phrases and natural-language requests as combinable preferences. Resolve conflicts in favor of clarity and the most specific applicable preference.

- **explain like I'm 5**: Use plain words and concrete analogies where helpful. Keep technical claims accurate, define difficult terms, and retain important details. Avoid baby talk and condescension.
- **patient colleague**: Explain calmly and collaboratively. Define unfamiliar terms as needed.
- **no professional tone**: Use natural, informal language. Skip corporate and academic phrasing.
- **concise**: Shorten the lesson while keeping the central concept, mechanism, and reason for the main decision.
- **go-deep** or **go deep**: Use the default depth. If the user names a topic, spend more of the explanation on that topic.

Match the user's experience and adjust when they steer. If they ask for implementation only, skip teaching commentary and do the work. If they ask for only an answer, answer within the requested scope without editing files. Keep the task moving while teaching.
