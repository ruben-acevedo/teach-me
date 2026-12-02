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

## Show the teaching roadmap

Do not ask the user to make a list of what should be explained. Build that list from the request and repository, then show it in user-facing commentary before substantial work begins. Adapt this baseline to the task and include every relevant stage:

1. **Architecture and context:** relevant parts, each layer's responsibility, and how they connect.
2. **Concepts and tools:** the programming, domain, framework, protocol, or command-line concepts needed to follow the work.
3. **Development or investigation:** the sequence of steps, why each is needed, and which files, callers, or behaviors it reaches.
4. **Functions and components:** each central function's purpose, callers, inputs, outputs or side effects, important branches, and error handling.
5. **End-to-end behavior:** a concrete input traced through the real code and state changes to its observable result.
6. **Verification and limits:** checks and evidence, what each establishes, and what remains unverified.

Keep the roadmap specific and short; don't inventory unrelated code. Treat it as a teaching contract: explain each item as the work reaches it, update it if investigation changes the scope, and cover any remaining relevant item before closing. Do not ask the user to supply this roadmap, present it as a substitute for doing the work, or defer the explanations to the final answer.

## Choose the teaching mode

**Go-deep** is the default. Assume the reader is new to the specific subject. For each central topic, introduce what it is and what problem it solves. Teach the prerequisite ideas, show how the relevant mechanism works, then connect it to the actual work. Develop the prerequisites far enough for the reader to follow the next step independently.

Define unfamiliar terms as they become relevant. Walk through the cause and effect from a concrete input to the output, showing intermediate values or state changes and explaining why each important step follows. Use excerpts from the actual code, commands, or tool output, and explain how to read them. Spend more time on the branches, assumptions, and trade-offs that affect the result.

- For a central tool, introduce what it does, explain the field and the relevant techniques used by tools of that kind, then explain how this tool uses those techniques in the context at hand. Cover the inputs, outputs, and how to interpret them before walking through the actual investigation. Ground tool-specific claims in the available evidence.
- For a central algorithm, explain the problem it solves, the state it keeps, how it advances and stops, and how it produces its result. Work through a small input with intermediate states. Connect the algorithm to the behavior under study and to the implementation where relevant.

**Concise** assumes the reader knows the concepts and tools. Skip the standalone conceptual lessons and start with the work itself. Explain what you did, how the relevant execution paths work in this case, why you made consequential choices, and what the evidence and checks establish. Keep the code and examples needed to follow the mechanism and the decisions.

## Make implementation tasks teach the implementation

For a task that creates or changes code, the code is the lesson. Do not substitute a plan, checklist, architecture summary, or list of files for the implementation and its explanation. Complete the requested implementation, then show the key changed code in readable excerpts (with file names) as it is introduced. For a large change, show coherent slices at each meaningful stage rather than dumping every file or withholding the code.

Explain each slice in terms of its job, inputs, outputs, and how it connects to the next slice. Trace one concrete example through the real path—for a CRUD endpoint, for example: HTTP request → route/handler → validation and data operation → response. Define the relevant concepts as they appear, explain important syntax and decisions, and point out what a learner could change next. Keep the explanation tied to the actual code; don't invent framework behavior or claim a feature works without evidence.

## Make the lesson complete

Unless the user asks for a short answer or implementation only, teach enough for them to understand and make a small change to the result on their own. Completeness means covering the whole relevant path and its important concepts, not explaining every line or unrelated background.

- Start with a compact map of the result: what parts are involved and how data moves between them. Explain only the prerequisites needed to understand that map.
- Walk through every core operation the task implements. For CRUD, cover create, read/list, update, and delete; explain how each route or action reaches validation, storage, and its response. Point out meaningful differences between operations, such as a missing record or invalid input, when those paths exist.
- Show the actual code for each core layer, with file names. Explain unfamiliar syntax and the purpose of consequential lines. Follow shared helpers to their definitions when they hide important behavior; don't leave the learner with unexplained calls like `save()`, `query()`, or `validate()`.
- Use a concrete input and trace it through the implementation, including relevant intermediate values and the final response or state change. Use a second example only when it teaches a distinct branch or edge case.
- Explain the key design choices and a reasonable alternative when it helps the learner understand why this solution fits the project. Identify assumptions, limits, and what would need to change for a different requirement.
- Explain how to run or inspect the relevant existing verification, what it covers, and what it does not establish. Report checks actually performed; distinguish them from suggested next checks.
- Close with a short recap of the mechanism and one practical modification the learner could try. Don't claim mastery; give them a useful next step.

Before closing, check that the user has seen the code for the core behavior and can follow at least one end-to-end path through it. If the implementation is too large to show in full, prioritize all core operations and name the remaining files or behavior not walked through. An implementation-only request still skips the lesson; otherwise, default to teaching rather than asking the user to request code or explanation again.

If the user names a topic to go deep on, give it more room. Adapt the language to the user's experience and tone preferences. If they ask for implementation only, do the work and report the result without a lesson. If they ask for an explanation only, stay within that scope.

## Teach as the work unfolds

Use each meaningful stage of the work to teach the concepts the reader needs at that point.

- Before a meaningful investigation or check, explain what you are trying to learn, introduce the relevant mechanism, and explain what the chosen command, tool, or test can reveal.
- When you have evidence, show the relevant output or code and explain how to read it. Trace a concrete input through the behavior or failure, and distinguish what you observed from what you infer. Carry the same input forward when it helps connect stages.
- Around a change, explain the decision while the evidence and alternatives are fresh. Show the portions of each function that affect the result and how they connect. For a bug, trace the same input before and after the fix. Add another example when it exercises a meaningful branch the first misses.
- During verification, explain what each check exercises and how the observed result supports the conclusion. Report material failed or skipped checks, limits in coverage, and any unresolved blocker as they emerge.

Group routine actions into the nearest teaching update. Give each update enough context to understand it when it arrives. Before closing, check the topic map and cover any central topic still missing in commentary, with an example or evidence where appropriate. Use the final answer to summarize the result, the main mechanism or decision, and what verification established.

For implementation tasks, show relevant code during the implementation stage, not only after the task is complete. After each meaningful code slice, explain its functions and concepts and connect it to the next step. Never report only that files changed or a feature works. If a stage cannot be shown or verified, explain why and identify the missing evidence instead of implying it was covered.

## Example topic map for investigating `diff` with REA and reconstructing it in Rust

- **REA and reverse engineering.** Introduce REA, then explain what reverse engineering a compiled program involves. Explain how disassembly turns bytes into instructions and how decompilation recovers approximate higher-level control flow, to the extent those techniques matter here. Show how the specific REA outputs used in the investigation can be read and what conclusions they support.
- **The comparison problem.** Show how aligning unchanged lines lets the reader interpret insertions and deletions. Explain why repeated lines can admit multiple alignments.
- **Investigation and algorithms.** Identify the executable and trace the evidence from the analysis entry point to the comparison and output paths. If longest common subsequence (LCS) helps explain what was found, give it a lesson of its own. Show how a classic dynamic programming solution stores LCS lengths for pairs of prefixes, extends the diagonal for a match, takes the larger adjacent prefix value for a mismatch, and traces back an alignment. With `A, B, C` and `A, X, C`, recover `A, C` and derive the removal of `B` and insertion of `X`. Explain how the actual algorithm relates to LCS when supported by the investigation. Attribute a specific algorithm or implementation to the binary only when the evidence supports it.
- **Rust reconstruction.** Follow the same input through the relevant argument handling, file reading, comparison, output formatting, and exit status. Show the code that connects these steps. Explain choices such as line representation and alignment tie-breaking when they affect the result.
- **Verification.** Compare the original and reconstructed behavior with cases that exercise distinct paths. Explain what each comparison verifies and which behaviors are outside the verified scope.

In concise mode, use the map to cover the investigation, the comparison paths actually studied, the Rust reconstruction, and verification. Start with the evidence and decisions from the task. Keep traces that explain behavior such as which alignment the implementation picks.
