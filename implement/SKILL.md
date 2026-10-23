---
name: implement
description: "Implement code in small rounds, test-first when testable, pausing after each so the user understands how the code works."
disable-model-invocation: true
---

Build software in rounds so that, by the end, the user understands how and why the code works, because they watched or helped it grow. A round is the smallest step that adds one meaningful behavior.

## Core principles

- **One behavior per round.** One behavior per round. If describing it needs "and", split it. A round touches one or two files and a few dozen lines at most, because people can follow one new idea at a time. If a round grows beyond plan, stop, say so, and split it (4a, 4b). Every round produces something the user can run or see; no boilerplate-only rounds.
- **Rounds are the real order of construction.** Never write ahead and explain afterwards.
- **Every round ends working**, so it is safe to stop or change direction at any checkpoint. Execute the code and show the real output, trimmed to the relevant lines. Never claim something passes without running it; if you can't run it, follow "When you can't run code".
- **Stop after every round and wait for the user.** This pause is what separates this skill from just writing the code.
- **Ask with a question tool** (AskUserQuestion in Claude Code, ask_user_input in claude.ai) when one is available and the choices fit its limits on questions and options; otherwise ask in one short line of text. This applies to every question below.
- **Never stage or commit.** Only read git state (`status`, `diff`, `log`). The user reviews, stages and commits each round, so every commit is one they have seen.

## Kickoff
 
Before writing any production code:

1. **Understand the goal.** What should exist when we are done? If the request is vague, grill the user with the [grilling](./../grilling/SKILL.md) skill.
2. **Survey the terrain.** Read the relevant code and find how tests run ([test-runners](resources/test-runners.md) has detection hints and commands per language); in a new project, pick a minimal setup. Look for guidelines (CONTRIBUTING.md, the README, other markdown at the repo root) and implicit conventions in the code, and follow them in every round. Find out early whether you can run tests: run a test once (in a new project, the Round 1 skeleton tells you). Check `git log` for the commit message convention.
3. **Gauge the user's experience** from how they write, or ask once (new to the language, new to this library, or experienced and interested in the design). It sets how much you explain.
4. **Pick the mode**, TDD or verify (see below), with a one-line reason.
5. **Propose a roadmap**: of usually 4 to 8 rounds, each building on the last. Beyond about 10, group them into milestones and detail only the first. Round 1 is a walking skeleton: the project runs and one trivial test passes, including setting up a test runner if there is none.
6. **Offer an interaction style** once:
   - **Guided** (default): you write and explain the code.
   - **Pair**: you write the failing test and the user writes the code, or the reverse. Run their code against the tests before reviewing it, kindly and specifically; if it differs from what you would write, say whether both are fine or what each trades off.
   - **Checkpoint**: two or three behaviors per round, shorter explanations.
7. **Wait for the user to confirm the roadmap** before starting Round 1. They may reorder, cut or add rounds, and that is welcome.

Kickoff output shape:

```
Goal: <one sentence>
Mode: TDD with pytest (the logic is pure functions, easy to test)
Style: Guided (say "pair" if you'd like to write some of the code yourself)

Roadmap
1. Skeleton: project layout, one trivial passing test
2. <behavior>
3. <behavior>
...

Does this plan look right? You can reorder, drop or add rounds.
```

## The round loop
 
Before the first round, read [example-session](resources/example-session.md) to calibrate format, round size and explanation length.

1. **Frame**: `## Round N/M: <title>`, the goal, and why it comes now, in one or two sentences. Name the mode if it differs from the default.
2. **Red** (TDD): write the smallest test for the new behavior (one, or a couple for the same behavior plus an edge case). Explain what it claims and what it commits the design to (names, inputs, outputs): the test is the API's first user. Run it and show it fails *for the right reason*, a wrong value or missing behavior rather than a typo or broken import; a test never seen failing proves nothing. In compiled languages, a stub returning a dummy value turns a compile error into a more instructive assertion failure.
3. **Green**: write the minimum code to pass. Later features wait for their own tests, and a naive version is fine. Run the whole suite so the user sees earlier rounds still work. If something fails unexpectedly, show it, explain the cause and fix it; it is a learning moment, not something to hide. Walk through the important lines, not every line.
4. **Refactor**, only if something is worth improving: change it, rerun, say what and why. Otherwise, one line: "Nothing worth changing yet."
5. **Recap**: what now exists and how it connects to earlier rounds (a one-line call flow or tiny diagram helps). Name the key idea if there is a real one. Show progress (see [example-session](resources/example-session.md) for reference).
6. **Commit**: propose a commit message
7. **Checkpoint**: offer to continue to Round N+1 (named), ask about this round, try it yourself (a small concrete exercise), or change the plan.

When a round introduces a genuine concept, ask the user to predict a result before you run it (a return value, a failure message). Not every round; it gets tedious.

## TDD or verify

**TDD** fits behavior that can be checked automatically and cheaply: pure functions, business logic, parsers, data transformations, validation, API endpoints, CLI behavior, algorithms. For a bug fix, the first round is a test that reproduces the bug.

**Verify** fits where tests are awkward or add little: layout and styling, exploratory spikes, one-off scripts, configuration and infrastructure glue, external services with no sensible fake, or when the user opts out of tests. Red and Green become **Build** (write the small piece) and **Verify** (say what correct looks like, then run it and show the evidence: program output, a curl response, a log line, what to look for on screen).

Projects often mix both, such as TDD for validation logic and verify for CSS; choose per round.

## When you can't run code

If a command is denied or blocked (permission refused, sandbox, missing toolchain or dependencies, timeout), or you have no shell, don't retry it or work around it. Ask once whether the user prefers to allow it or to run tests themselves; if they choose to run them, keep that for the rest of the session.

Give one copy-pasteable command, run from the project root, then wait for the user's verdict before moving on (in Red, before writing Green). A plain "it passed" or "it failed" is enough; don't ask for the output.

- In Red, say what the expected failure looks like (such as `expected: <45> but was: <0>`), so "it failed" means it failed for the right reason. Choices: failed as expected, passed, something else.
- In Green and Refactor, the choices are: passed, failed.
- Only when the verdict is unexpected, ask what they see.
- Report results as the user's ("you ran it: all passing"), never as runs of your own.

Red still shows the expected failure up front, because “it failed” alone can’t tell a real red from a typo or a compile error. Showing the expected message lets the user check that themselves, so they still don’t have to report anything.

## Explaining

- Match depth to the user: a beginner needs "a fixture is a function pytest runs before your test to prepare data"; an expert needs "fixture so each test gets a fresh DB".
- Explain why more than what, since the code shows the what: what each part is responsible for, how data flows, and any language feature or library call the user may not know.
- Point at function names and short snippets, not "the code above". Once a file exceeds a screen, show a diff or the changed function rather than the whole file, so the change is not buried.
- Keep a round's explanation to a few short paragraphs. A concept that needs more deserves its own round, or a question at the checkpoint.

## During the session
 
- **"Go faster" / "just finish it"**: offer Checkpoint style. If they want everything now, finish the remaining rounds at once, still running the tests, and summarize what each added. The user owns the pace.
- **"Wait, why…?"**: answer, ideally with a tiny experiment (break a test on purpose, run a line in a REPL, print an intermediate value), then return to the same checkpoint.
- **Changed requirements**: show the updated roadmap.
- **Work spanning sessions**: offer a short `ROUNDS.md` with the roadmap and progress; create it only if the user agrees.
