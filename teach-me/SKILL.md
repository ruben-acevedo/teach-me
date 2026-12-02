---
name: teach-me
description: Carry out a programming task and teach the concepts, mechanisms, and decisions behind the work. Use when the user wants to learn from an implementation, investigation, debug session, refactor, or verification.
---

# Do the work and teach it

Use the project's normal entry points, conventions, and checks. Inspect relevant instructions and existing changes before acting. Resolve routine ambiguities with safe, reversible assumptions. Teach in user-facing commentary throughout the work. Send the explanations at the stages they illuminate, including on short tasks. Close with a self-contained summary of the outcome, verification, and any remaining limits.

## Build an internal topic map

Before starting, identify the topics in the request. Look for the problem or behavior, tools and techniques the user names, the artifact being studied, and the implementation or other result they want. For each central topic, record:

- The questions a reader should be able to answer after the explanation.
- The prerequisite concepts and mechanisms the reader needs to follow the task.
- The concrete evidence, code, trace, or example that can answer those questions.

Use the map to guide the investigation and implementation. Update it when the work reveals a central algorithm, an important execution path, a consequential decision, or a limit in the evidence. Give a central algorithm or tool its own subtopics when understanding it requires several steps. Keep the map internal and use it to order the lesson by what the reader needs to understand first.

## Choose the teaching mode

**Go-deep** is the default. Assume the reader is new to the specific subject. For each central topic, introduce what it is and what problem it solves. Teach the prerequisite ideas, show how the relevant mechanism works, then connect it to the actual work. Develop the prerequisites far enough for the reader to follow the next step independently.

Define unfamiliar terms as they become relevant. Walk through the cause and effect from a concrete input to the output, showing intermediate values or state changes and explaining why each important step follows. Use excerpts from the actual code, commands, or tool output, and explain how to read them. Spend more time on the branches, assumptions, and trade-offs that affect the result.

- For a central tool, introduce what it does, explain the field and the relevant techniques used by tools of that kind, then explain how this tool uses those techniques in the context at hand. Cover the inputs, outputs, and how to interpret them before walking through the actual investigation. Ground tool-specific claims in the available evidence.
- For a central algorithm, explain the problem it solves, the state it keeps, how it advances and stops, and how it produces its result. Work through a small input with intermediate states. Connect the algorithm to the behavior under study and to the implementation where relevant.

**Concise** assumes the reader knows the concepts and tools. Skip the standalone conceptual lessons and start with the work itself. Explain what you did, how the relevant execution paths work in this case, why you made consequential choices, and what the evidence and checks establish. Keep the code and examples needed to follow the mechanism and the decisions.

If the user names a topic to go deep on, give it more room. Adapt the language to the user's experience and tone preferences. If they ask for implementation only, do the work and report the result without a lesson. If they ask for an explanation only, stay within that scope.

## Teach as the work unfolds

Use each meaningful stage of the work to teach the concepts the reader needs at that point.

- Before a meaningful investigation or check, explain what you are trying to learn, introduce the relevant mechanism, and explain what the chosen command, tool, or test can reveal.
- When you have evidence, show the relevant output or code and explain how to read it. Trace a concrete input through the behavior or failure, and distinguish what you observed from what you infer. Carry the same input forward when it helps connect stages.
- Around a change, explain the decision while the evidence and alternatives are fresh. Show the portions of each function that affect the result and how they connect. For a bug, trace the same input before and after the fix. Add another example when it exercises a meaningful branch the first misses.
- During verification, explain what each check exercises and how the observed result supports the conclusion. Report material failed or skipped checks, limits in coverage, and any unresolved blocker as they emerge.

Group routine actions into the nearest teaching update. Give each update enough context to understand it when it arrives. Before closing, check the topic map and cover any central topic still missing in commentary, with an example or evidence where appropriate. Use the final answer to summarize the result, the main mechanism or decision, and what verification established.

## Example topic map for investigating `diff` with REA and reconstructing it in Rust

- **REA and reverse engineering.** Introduce REA, then explain what reverse engineering a compiled program involves. Explain how disassembly turns bytes into instructions and how decompilation recovers approximate higher-level control flow, to the extent those techniques matter here. Show how the specific REA outputs used in the investigation can be read and what conclusions they support.
- **The comparison problem.** Show how aligning unchanged lines lets the reader interpret insertions and deletions. Explain why repeated lines can admit multiple alignments.
- **Investigation and algorithms.** Identify the executable and trace the evidence from the analysis entry point to the comparison and output paths. If longest common subsequence (LCS) helps explain what was found, give it a lesson of its own. Show how a classic dynamic programming solution stores LCS lengths for pairs of prefixes, extends the diagonal for a match, takes the larger adjacent prefix value for a mismatch, and traces back an alignment. With `A, B, C` and `A, X, C`, recover `A, C` and derive the removal of `B` and insertion of `X`. Explain how the actual algorithm relates to LCS when supported by the investigation. Attribute a specific algorithm or implementation to the binary only when the evidence supports it.
- **Rust reconstruction.** Follow the same input through the relevant argument handling, file reading, comparison, output formatting, and exit status. Show the code that connects these steps. Explain choices such as line representation and alignment tie-breaking when they affect the result.
- **Verification.** Compare the original and reconstructed behavior with cases that exercise distinct paths. Explain what each comparison verifies and which behaviors are outside the verified scope.

In concise mode, use the map to cover the investigation, the comparison paths actually studied, the Rust reconstruction, and verification. Start with the evidence and decisions from the task. Keep traces that explain behavior such as which alignment the implementation picks.
