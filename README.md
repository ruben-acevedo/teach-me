# teach-me

A Codex skill for learning from implementations, investigations, debugging, refactors, and verification in your repository. Codex teaches as the work unfolds, explaining the context, concepts, evidence, and decisions when they become relevant. The final answer summarizes the outcome and verification. The default is `go-deep`.

## Requirements

Use a current Codex client with local skill support, such as Codex CLI, the IDE extension, or Codex in the ChatGPT desktop app. The skill has no runtime dependencies. The task itself may require your project's usual tools and permissions. [Codex skill documentation](https://learn.chatgpt.com/docs/build-skills)

## Install

### From GitHub

Once the repository is published, paste the following into Codex. Replace `OWNER` with the GitHub owner and adjust `main` if needed. Use the URL of the directory containing `SKILL.md`.

```text
$skill-installer install https://github.com/OWNER/teach-me/tree/main/teach-me
```

This uses the bundled installer and requires access to the repository. If the skill does not appear after installation, restart Codex. [OpenAI's installer examples](https://github.com/openai/skills#installing-a-skill)

### From a local checkout

Run these shell commands from the root of a checkout of this repository.

```sh
mkdir -p "$HOME/.agents/skills/teach-me"
cp teach-me/SKILL.md "$HOME/.agents/skills/teach-me/SKILL.md"
```

For a project-scoped install, copy the skill file to `.agents/skills/teach-me/SKILL.md` in the target repository instead. Choose one scope to avoid duplicate entries.

## Use

Open your target project in Codex, type `$teach-me` in the prompt, and add the task. Choose the skill from the selector if your client shows one. The skill format has no mechanism to register `/teach me` as a native slash command. Codex may also select a skill based on its description, so use the explicit mention when you want to request it directly. [Build skills](https://learn.chatgpt.com/docs/build-skills) · [Codex developer commands](https://developers.openai.com/codex/cli/slash-commands)

### Explanation preferences

| Preference | What to expect |
| --- | --- |
| `explain like I'm 5` | Plain words and concrete analogies with technical accuracy and a respectful tone. |
| `patient colleague` | Calm, collaborative explanations with definitions where needed. |
| `no professional tone` | Informal, natural language without corporate or academic phrasing. |
| `concise` | Just enough detail to follow the work. |
| `go-deep` or `go deep` | The default. Follow the underlying concepts, tool internals, algorithms, code, and decisions as the work happens, with concrete inputs, intermediate states, and explanations of what the checks establish. For implementation tasks, expect the actual code for each core layer, all requested operations, an end-to-end trace, and enough context to make a small change yourself. |

These are prompt preferences. Combine them or describe your own in natural language. When preferences conflict, Codex should favor clarity and follow the more specific preference.

```text
$teach-me Fix CSV import so blank rows are skipped. Explain like I'm 5 and keep it concise. I'm learning Python and already know programming logic.
$teach-me Fix the stale data bug in the cache. Go deep on invalidation and its trade-offs, but keep the tone informal and define unfamiliar terms.
$teach-me Add a test for empty input. I want to understand the concepts without much theory.
$teach-me Build a simple CRUD for books in this project. Show the code you add and teach me how a request travels from the route to storage and back.
```

In the default lesson, every task begins with the problem and the concepts needed to understand it. As the work unfolds, Codex reads code and configuration with you in small pieces and explains each command, its arguments, its effects, and how its output guides the next step.

For the CRUD request, the lesson opens with someone saving a book. It explains how the browser reaches the server, what an HTTP request carries, and how the response tells the browser what happened. Codex then follows that same book into the first relevant lines of code. Codex should implement the feature and teach from the code: show the route, handler, validation, and persistence; explain create, read, update, and delete; then trace a concrete request through to its response and explain how to run the relevant checks. A plan or file-by-file checklist without the core code is not a completed teaching answer. The goal is for the learner to understand the path well enough to make a small change, not to read every unrelated line in the project.

Suppose the CSV parser yields `[]` for an empty line and the importer immediately reads `row[0]`. During investigation, Codex shows that lookup in the parsing loop and explains why it raises an index error. As it edits the loop, Codex traces the same input through the new check before the lookup. During verification, it explains why `,,` yields three empty fields and can still be subject to validation, then reports what the checks showed for each case. An implementation-only request skips the teaching, and an answer-only request stays within the requested scope.

## Limitations

The skill guides Codex through instructions. The client, available tools, repository permissions, and user preferences affect the work and which progress messages are visible. The skill cannot grant access or guarantee that a check can run. GitHub installation uses the bundled installer. OpenAI recommends plugins for packaged distribution, which this project does not currently provide. [Codex distribution guidance](https://learn.chatgpt.com/docs/build-skills#distribute-skills-with-plugins)

## Contribute

When the repository is published, open an issue or pull request with a sample prompt, what happened, and what you expected. Keep instructions framework-neutral and focused. When changing the workflow, try a small repository edit with both a concise and a detailed prompt. Check that the commentary explains the actual investigation, edits, and checks as they happen, and that the final answer summarizes the result.

## License

[MIT](LICENSE), copyright © 2026 Rubén Acevedo.
