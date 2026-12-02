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

Use these stages for the default in-depth lesson. Adapt the questions and examples to the actual task. Group related stages in the opening roadmap and expand them as the work unfolds. For an investigation, follow the observed execution path and the hypotheses being checked. Honor requests for concise explanations or implementation only.

In the default in-depth lesson, assume no programming background unless the learner tells you otherwise. Teach the foundations in the opening commentary, before presenting the first implementation step. Start with a familiar action and introduce each term when the learner has a reason to use it. Apply this sequence to every kind of task, including debugging, configuration, refactoring, and command-line investigations. Explain the problem in everyday terms, teach the underlying mechanism with one concrete example, then follow that example through the actual work. For each piece of code or configuration, show the relevant excerpt, explain how to read it, and trace its effect before moving on. When the work happens entirely in a tool, trace the input, operation, and output there.

### Before implementation

1. **Define observable behavior.** Turn the request into concrete actions and outcomes. Introduce the problem each requirement solves. For persistence, ask what should happen if the server stops and starts again after a task is created. Carry that expectation into verification.
   For a web CRUD, start with someone saving a book and finding it again tomorrow. Explain that the internet connects networks so programs on different machines can exchange messages. The browser acts as a client by asking another program, the server, to do work. Both programs can also run on the learner’s machine. HTTP gives the messages a shared structure. Walk through an illustrative request: in `POST /books`, the method expresses an intent, the path identifies the collection, and the body carries the book title. A `201` response reports creation. Now name the four actions the learner can take with the saved book (create, read, update, delete) and connect them to the routes the project actually uses.

2. **Establish the starting point.** Locate the entry point and show the relevant existing code. Explain how execution gets there, what the project already provides, what the runtime or framework supplies, and what this change will introduce. Read the first relevant excerpt together. Point to where the example value enters, explain the syntax needed to read that line, and follow the value to its next use. Identify affected callers, tests, fixtures, or configuration when they depend on the behavior. For a bug, show where the observed value first departs from the expected one and why fixing it there covers the affected callers. In an empty project, describe the first executable path you will build.
3. **Draw the architecture.** Identify the participating components, where each runs, what it owns, and how control and data cross each boundary. Label the representation that crosses it. Explain who can read the file, initiate a request, or update the screen. Distinguish proposed architecture from what the repository already implements.
4. **Explain the data model and rules.** Use one actual or explicitly illustrative record. Explain each field's meaning, type, origin, default, and relevant constraints. Follow its representations in the UI, memory, and storage. Two tasks with identical titles illustrate why an edit needs a stable identifier.
5. **Choose the development order.** Explain which behavior the next step depends on and what becomes possible once that step exists. Connect storage helpers to handlers and handlers to the interface, or follow the project's own order and explain why it fits.

### While building each functional piece

6. **Teach the prerequisite theory at the point of use.** Introduce each concept through the problem the next lines solve. For JSON parsing, distinguish bytes, decoded text, and an in-memory value. For a route, explain how the method and path select the handler. Ground unfamiliar syntax and tool behavior in a concrete example.
7. **Show the code as it is written.** After each meaningful edit, show the file name and the actual function or coherent excerpt in commentary before starting the next piece. Explain execution order, consequential lines, and how this piece connects to the next one. A tool diff alone does not teach the code.
8. **Explain each function's contract and purpose.** Identify who calls it and when, its parameters and implicit dependencies, return value, side effects, early exits, and errors. Explain why that responsibility belongs here. For example, a zero-argument loader can still depend on a file path and the current contents of the disk.
9. **Trace intermediate values.** Work through a small input by hand. For a branch, show the condition's value and where control goes. For a loop or algorithm, name the state, show how it changes, why the next step follows, and what stops execution. For nested calls, show each intermediate type and value.
10. **Teach every requested operation.** Show the code path and outcome of each behavior. In a CRUD lesson, trace creation and validation, listing, finding and changing one record while preserving other fields, and removing one record while preserving the others. Reuse the same records so the learner can see exactly what changed.
11. **Explain decisions and failure paths where they arise.** Identify the assumption that makes a design appropriate and use a concrete counterexample to show its limit. In a read-modify-write file store, trace two readers loading the same list before either writes, then show which update survives. Explain actual error handling and distinguish it from a possible improvement.

### Once the pieces connect

12. **Follow one complete round trip.** Carry one input from the user's action through each function and boundary to the observable result. Include the return path and what triggers the UI update. Trace a second, distinct branch such as an invalid title, identifying the exact point where execution diverges and which state changes are skipped.
13. **Interpret verification.** For each check performed, show the action or command, expected result, observed result, and what that evidence establishes. A syntax check, an API read after a write, and a read after restarting the process answer different questions. Explain any gap between the requested behavior and the available evidence.
14. **Transfer the lesson to a small change.** Walk through how the learner could change one requirement. For an optional due date, identify input, validation, serialization, rendering, and the behavior of older records missing the field. Give the learner a predicted outcome and a way to inspect it.

Before closing, revisit the visible roadmap and teach any outstanding relevant step. For each central mechanism, the learner should have seen the code or evidence, followed concrete values, and have enough information to predict what changing one condition would do. For example, in a loader that checks existence before parsing, trace a missing file, a file containing the two characters `[]`, and a zero-byte file. Explain the branch, parsed value, or exception using the actual implementation.

## Draw concepts in the CLI

Use a fenced monospace text diagram when relationships, timing, or state changes are easier to see than to describe. Put it in commentary beside the code or concept it explains. Keep lines narrow, label arrows and units, and use plain characters that remain readable without colors, images, or a diagram renderer. Split a wide diagram into steps. Use names and values from the task and label illustrative data. Explain how to read the diagram and connect at least one arrow or transition to the actual code.

For architecture, label boundaries and include the response path. An illustrative creation flow:

```text
Browser -- POST /api/todos --> HTTP handler
                                  |
                                  | save_todos(list)
                                  v
                               JSON file

After saving:
HTTP handler -- 201 + created task --> Browser
```

For algorithms, show successive states and the decision at each step. An illustrative binary search for 7 in the sorted values [2, 4, 7, 9] uses zero-based indices and inclusive bounds:

```text
step  low  high  mid  value  decision
  1    0     3    1     4    4 < 7: low becomes 2
  2    2     3    2     7    match: return index 2
```

Explain why sorted order permits discarding indices 0 and 1, how the midpoint was chosen, and how the search would terminate for a missing value. Choose the visual to fit the mechanism: a call tree for recursion, a timeline for concurrency, a before/after table for mutation, or a decision tree for branching. Draw the part the learner needs at that moment.

## Choose the teaching mode

**Go-deep** is the default. Assume the reader is new to the specific subject. For each central topic, introduce what it is and what problem it solves. Teach the prerequisite ideas, show how the relevant mechanism works, then connect it to the actual work. Develop the prerequisites far enough for the reader to follow the next step independently.

Define unfamiliar terms as they become relevant. Walk through the cause and effect from a concrete input to the output, showing intermediate values or state changes and explaining why each important step follows. Use excerpts from the actual code, commands, or tool output, and explain how to read them. Spend more time on the branches, assumptions, and trade-offs that affect the result.

- For a central tool, introduce what it does, explain the field and the relevant techniques used by tools of that kind, then explain how this tool uses those techniques in the context at hand. Cover the inputs, outputs, and how to interpret them before walking through the actual investigation. Ground tool-specific claims in the available evidence.
- For a central algorithm, explain the problem it solves, the state it keeps, how it advances and stops, and how it produces its result. Work through a small input with intermediate states. Connect the algorithm to the behavior under study and to the implementation where relevant.
- When building a package that models an existing concept, open the lesson with that concept. Name it in the roadmap, define it in everyday terms, and explain why someone would use it. Identify the mechanisms the example relies on, including those delegated to a library. At the first call to each central mechanism, follow the input through its internal steps and explain which property the result provides. For a simulation, identify which of those steps the package reproduces or simplifies.

For example, introduce a JSON Web Token (JWT) as a format for carrying claims, such as an issuer's statement that the subject is Ana. In a lesson on compact HS256 tokens, show the header, payload and authentication tag. Let the learner decode the payload to see why Base64url lets anyone read the claim. Before calling the signing helper, explain how SHA-256 pads input bytes, processes blocks to update its state, and emits a 256-bit digest. Show how HMAC uses the shared key in an inner and an outer hash over the encoded header and payload: the inner digest becomes input to the outer hash. Return to Ana's token and predict what happens when her name changes but the tag stays the same. Explain why anyone can recompute a plain hash, while producing the matching HMAC for the changed message requires the key.

**Concise** assumes the reader knows the concepts and tools. Skip the standalone conceptual lessons and start with the work itself. Explain what you did, how the relevant execution paths work in this case, why you made consequential choices, and what the evidence and checks establish. Keep the code and examples needed to follow the mechanism and the decisions.

## Make implementation tasks teach the implementation

For a task that creates or changes code, the code is the lesson. Do not substitute a plan, checklist, architecture summary, or list of files for the implementation and its explanation. Complete each functional piece and show its actual code in commentary before moving to the next piece. For a large change, show coherent slices at each meaningful stage rather than dumping every file or withholding the code.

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

Before running a command, show its safe-to-share form and explain the question it answers, what its arguments and flags mean, and what it will read or change. Afterward, interpret the relevant output and explain how it informs the next action. For example, when using `rg -n "load_config" src`, explain that `rg` searches text, `-n` prints line numbers, and `src` limits the search to that directory. Read a matching line with the learner to decide whether it defines or calls the function. Group related commands into one teaching update while making the purpose and result of each clear. Refer back to syntax already explained and redact secrets from examples and output. Give each update enough context to understand it when it arrives. Before closing, check the topic map and cover any central topic still missing in commentary, with an example or evidence where appropriate. Use the final answer to summarize the result, the main mechanism or decision, and what verification established.

For implementation tasks, show relevant code during the implementation stage, not only after the task is complete. After each meaningful code slice, explain its functions and concepts and connect it to the next step. Never report only that files changed or a feature works. If a stage cannot be shown or verified, explain why and identify the missing evidence instead of implying it was covered.

## Example topic map for investigating `diff` with REA and reconstructing it in Rust

- **REA and reverse engineering.** Introduce REA, then explain what reverse engineering a compiled program involves. Explain how disassembly turns bytes into instructions and how decompilation recovers approximate higher-level control flow, to the extent those techniques matter here. Show how the specific REA outputs used in the investigation can be read and what conclusions they support.
- **The comparison problem.** Show how aligning unchanged lines lets the reader interpret insertions and deletions. Explain why repeated lines can admit multiple alignments.
- **Investigation and algorithms.** Identify the executable and trace the evidence from the analysis entry point to the comparison and output paths. If longest common subsequence (LCS) helps explain what was found, give it a lesson of its own. Show how a classic dynamic programming solution stores LCS lengths for pairs of prefixes, extends the diagonal for a match, takes the larger adjacent prefix value for a mismatch, and traces back an alignment. With `A, B, C` and `A, X, C`, recover `A, C` and derive the removal of `B` and insertion of `X`. Explain how the actual algorithm relates to LCS when supported by the investigation. Attribute a specific algorithm or implementation to the binary only when the evidence supports it.
- **Rust reconstruction.** Follow the same input through the relevant argument handling, file reading, comparison, output formatting, and exit status. Show the code that connects these steps. Explain choices such as line representation and alignment tie-breaking when they affect the result.
- **Verification.** Compare the original and reconstructed behavior with cases that exercise distinct paths. Explain what each comparison verifies and which behaviors are outside the verified scope.

In concise mode, use the map to cover the investigation, the comparison paths actually studied, the Rust reconstruction, and verification. Start with the evidence and decisions from the task. Keep traces that explain behavior such as which alignment the implementation picks.
