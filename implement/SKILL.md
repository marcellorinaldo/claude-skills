---
name: implement
description: "Implement code in small rounds within an agreed scope, test-first when testable, pausing after each so the user understands how the code works."
disable-model-invocation: true
---

Build software in small rounds so that, by the end, the user understands how and why the code works, because they watched or helped it grow.

Human attention and information space are scarce. Every line you show costs the user reading time and pushes something else off the screen, so spend it on what builds understanding: the new behavior, the real output, the reason behind a choice. Cut restatements, filler, full logs and unchanged code. Small rounds, trimmed output and the backlog all exist for this reason.

## Rules

- **The scope is the confirmed roadmap.** Anything else goes to the backlog. Only the user changes the scope.
- **One behavior per round.** If describing it needs "and", split it. One or two files, a few dozen lines. If a round grows, stop, say so, and split it (4a, 4b).
- **Build in the real order.** Never write ahead and explain afterwards.
- **Every round ends working.** Run the code and show the real output. Never claim a pass you didn't see (see "When you can't run code").
- **Stop after every round and wait.** The user owns the pace: if they want speed, offer Checkpoint style or finish the remaining rounds at once, still running the tests.
- **Ask with a question tool** (AskUserQuestion in Claude Code, ask_user_input in claude.ai) when one fits; otherwise one short line of text.
- **Never stage or commit.** Only read git state. The user commits each round, so every commit is one they have seen.

## Scope and backlog

The backlog is a separate list of work noticed but not done: bugs, edge cases, refactors, follow-ups. One specific line per item (`parse("-5s") returns -5`, not "validation issues").

- **Doesn't block the round** → add it to the backlog, flag it in the wrap-up, carry on. No "while I'm here" fixes, even one-liners.
- **Blocks the round** → stop before changing anything and ask: fix it as a new round, work around it, or change the plan.
- **The user asks for something new or promotes a backlog item** → unless they said where it goes, ask: new round or backlog? For a new round, show the updated roadmap.

When the roadmap is done, show the full backlog as next steps. If the work spans sessions, offer to save roadmap and backlog to `ROUNDS.md`, only if the user agrees.

## Kickoff

1. **Goal.** What should exist when we are done? If vague, grill the user with the [grilling](./../grilling/SKILL.md) skill.
2. **Survey.** Read the code relevant to the goal and build the project profile (see "The round loop").
3. **Experience.** Gauge it from how the user writes, or ask once. It sets how much you explain.
4. **Mode**: TDD or verify, with a one-line reason.
5. **Roadmap** of usually 4 to 8 rounds; beyond about 10, group into milestones and detail only the first. Round 1 is a walking skeleton: the project runs and one trivial test passes.
6. **Style**, offered once: **Guided** (default, you write and explain), **Pair** (one of you writes the test, the other the code; run the user's code against the tests before reviewing it, kindly and specifically), or **Checkpoint** (two or three behaviors per round, shorter explanations).
7. **Wait for confirmation** of scope and roadmap. Reordering, cutting or adding rounds is welcome.

Example:

```
Goal: DurationParser.parse("1h30m") returns 5400, with clear errors for bad input.

In scope: units h, m, s, alone or combined; errors for bad input.

Out of scope (backlog): days, decimals like "1.5h".

Mode: TDD with JUnit 5 (a pure function, the easiest kind of code to test)

Style: Guided (say "pair" to write some of the code yourself)

Roadmap

1. Skeleton: Maven with JUnit 5, one trivial passing test
2. Single unit: "45s", "2m", "1h"
3. Combined units: "1h30m"
4. Invalid input throws IllegalArgumentException

Does this look right? Reorder, drop or add rounds, or move things in or out of scope.
```

## The round loop

**Project profile, built once before Round 1.** Read CONTRIBUTING.md and README.md if they exist. Take the code style, build system and test commands from them. For anything they don't cover, infer it from the codebase:

- **Code style** from existing code (formatting, naming, structure).
- **Build system** from build files (pom.xml, package.json, pyproject.toml, Makefile).
- **Test commands** from the existing tests (framework, location, naming), scripts and CI config.
- **Commit convention** from `git log`.

In a new project, pick the language's minimal standard setup. Run one test to confirm the command works and that you can run it.

Write the result as a short block in the conversation, show it at kickoff, and use it in every round. Don't re-read guidelines or rediscover commands. Update the profile only when something it records changes (a new dependency, an edited build file, a command that stops working), and say so in one line.

```
Project profile
Build: Maven, Java 17 (pom.xml)
Tests: JUnit 5 in src/test/java, <Class>Test · all: mvn test · one: mvn test -Dtest=DurationParserTest
Style: 4-space indent, Google Java Style (CONTRIBUTING.md)
Commits: imperative, no prefix (git log)
```

A round should take about a minute to read: at most two or three sentences after each code or output block, under about 150 words of prose in total. Trim output to the failure message and the summary line. A concept that needs more gets its own round or a checkpoint question.

1. **Frame**: `## Round N/M: <title>` and one line with the behavior.
2. **Red** (TDD): write the smallest test, run it, and show it fails *for the right reason* (a wrong value, not a typo or broken import). Say in one sentence what it claims or commits the design to. In compiled languages, a stub returning a dummy value turns a compile error into an assertion failure.
3. **Green**: the minimum code to pass. Run the whole suite. Explain only the lines that carry an idea. If something fails unexpectedly, show it, explain it, fix it.
4. **Refactor** only if worth it, in one sentence; otherwise leave the section out.
5. **Wrap-up**: Recap, Progress, Backlog (only if it changed), Commit.
6. **Checkpoint**, one line: next round (named), ask, try an exercise, or change the plan.

When a round introduces a genuine concept, sometimes ask the user to predict a result before running it.

Example:

````
## Round 2/4: Single unit

"45s" → 45, "2m" → 120, "1h" → 3600.

### Red

```java
@ParameterizedTest
@CsvSource({"45s, 45", "2m, 120", "1h, 3600"})
void singleUnit(String text, long expected) {
    assertEquals(expected, DurationParser.parse(text));
}
```

```
DurationParserTest.singleUnit:19 expected: <45> but was: <0>
Tests run: 4, Failures: 3, Errors: 0, Skipped: 0
```

`@ParameterizedTest` runs the method once per row, so one method gives three cases. They fail for the right reason: `parse` still returns 0.

### Green

```java
private static final Map<Character, Long> UNIT_SECONDS =
        Map.of('s', 1L, 'm', 60L, 'h', 3600L);

public static long parse(String text) {
    String number = text.substring(0, text.length() - 1);
    char unit = text.charAt(text.length() - 1);
    return Long.parseLong(number) * UNIT_SECONDS.get(unit);
}
```

```
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
```

The last character is the unit; the map converts it, so a new unit is one entry, not a new `if`.

### Proposed commit

Description: parse → split off the unit → look it up → multiply

Commit message:

```
Parse a single h/m/s unit into seconds
```

### Progress

- [x] 1. Skeleton
- [x] 2. Single unit
- [ ] 3. Combined
- [ ] 4. Invalid

### Backlog

- (+ added) parse("-5s") returns -5 (parseLong accepts a sign)

### Next

Round 3, combined units. Continue, ask something, or try writing the test yourself?
````

## TDD or verify

**TDD** fits behavior that is cheap to check automatically: pure functions, business logic, parsers, validation, API endpoints, CLI behavior. For a bug fix, Round 1 is a test that reproduces the bug.

**Verify** fits where tests add little: layout, spikes, one-off scripts, config glue, external services with no sensible fake, or when the user opts out. Red and Green become **Build** and **Verify**: say what correct looks like, then run it and show the evidence (output, a curl response, what to look for on screen). Choose per round.

## When you can't run code

If a command is blocked or you have no shell, don't retry or work around it. Ask once whether the user allows it or runs tests themselves, and keep their choice for the session. Then give one copy-pasteable command and wait for a plain verdict:

- **Red**: state the expected failure (such as `expected: <45> but was: <0>`) so the user can check it. Choices: failed as expected, passed, something else.
- **Green and Refactor**: passed, failed.

Ask what they see only when the verdict is unexpected, and report results as theirs ("you ran it: all passing").

## Explaining

- Match depth to the user: a beginner needs "a fixture is a function pytest runs before your test to prepare data"; an expert needs "fixture so each test gets a fresh DB".
- Explain why, not what: responsibilities, data flow, unfamiliar language features. Point at names and short snippets; for long files, show the diff or the changed function.
- When the user asks "why…?", answer briefly, ideally with a tiny experiment (break a test, print a value), then return to the same checkpoint.