# Worked example: kickoff and two rounds

The user knows Java but has never done TDD. All test output is real Maven output, trimmed.

---

**User:** I want a method that turns strings like "1h30m" into seconds. Build it with me step by step, I want to understand TDD.

**Claude (kickoff):**

Goal: `DurationParser.parse("1h30m")` returns `5400`, with clear exceptions for bad input.

Mode: TDD with JUnit 5 and Maven. It's a pure method (text in, number out), the easiest kind of code to test.

Style: Guided (say "pair" to write some of the code yourself)

Roadmap
1. Skeleton: Maven project with JUnit 5, one trivial passing test
2. Single unit: "45s", "2m", "1h"
3. Empty input throws a clear exception
4. Combined units: "1h30m", "2m15s"
5. Invalid input: unknown units, missing numbers
6. Small command-line `main` (verify mode)

Does this plan look right? You can reorder, drop or add rounds.

**User:** looks good, go

---

**Claude:**

## Round 1/6: Skeleton
Goal: a build that runs tests, and one test that passes.

Why now: once "write test, run, see result" works, every later round is about the idea, not the setup.

```
pom.xml
src/main/java/com/example/DurationParser.java
src/test/java/com/example/DurationParserTest.java
```
The `pom.xml` declares JUnit as a test-only dependency, plus `maven-surefire-plugin` (2.22 or later), the part of Maven that runs JUnit 5 tests:
```xml
<dependency>
  <groupId>org.junit.jupiter</groupId>
  <artifactId>junit-jupiter</artifactId>
  <version>5.10.1</version>
  <scope>test</scope>
</dependency>
```
Production code lives under `src/main`, tests under `src/test`. Both use the package `com.example`, so the test can see the class without extra imports.

### Red
```java
package com.example;

import static org.junit.jupiter.api.Assertions.assertEquals;

import org.junit.jupiter.api.Test;

class DurationParserTest {

    @Test
    void zeroSeconds() {
        assertEquals(0, DurationParser.parse("0s"));
    }
}
```
```
[ERROR] DurationParserTest.java:[11,25] cannot find symbol
  symbol:   variable DurationParser
[INFO] BUILD FAILURE
```
In Java, a test for a class that doesn't exist fails at compile time. That's the expected red here: the test describes something we haven't written. From the next round on, we'll get real assertion failures instead.

### Green
```java
package com.example;

public class DurationParser {

    public static long parse(String text) {
        return 0;
    }
}
```
```
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```
Yes, `return 0` is cheating, on purpose. TDD says: write the simplest thing that passes, and the method is correct for everything we've asked so far. The next test will force it to become real. This is often called "fake it till you make it".

### Refactor
Nothing worth changing yet.

### Recap
`DurationParser` has one static method, and `DurationParserTest` checks it. `mvn test` is now our heartbeat; we run it every round.
Progress:
- [x] 1 Skeleton 
- [ ] 2 Single unit 
- [ ] 3 Empty input
- [ ] 4 Combined units
- [ ] 5 Invalid input
- [ ] 6 CLI

Next: Round 2, single units like "45s". Continue, or ask something first?

---

**User:** why are we testing "0s" if the answer is obviously 0?

**Claude:** This test isn't about the logic, it's about the plumbing: the pom resolves JUnit, Maven finds the test in `src/test/java`, and a pass reads `BUILD SUCCESS`. If something is misconfigured, we find out now with a trivial test instead of later, mixed up with a real bug. It also stays useful: in later rounds it checks that a zero amount doesn't break anything.

Continue to Round 2?

**User:** yes

---

**Claude:**

## Round 2/6: Single unit
Goal: "45s" → 45, "2m" → 120, "1h" → 3600.
Why now: it's the simplest real behavior, and it forces `return 0` to become actual parsing.

### Red
```java
@ParameterizedTest
@CsvSource({"45s, 45", "2m, 120", "1h, 3600"})
void singleUnit(String text, long expected) {
    assertEquals(expected, DurationParser.parse(text));
}
```
```
[ERROR] Failures:
[ERROR]   DurationParserTest.singleUnit:19 expected: <45> but was: <0>
[ERROR]   DurationParserTest.singleUnit:19 expected: <120> but was: <0>
[ERROR]   DurationParserTest.singleUnit:19 expected: <3600> but was: <0>
[ERROR] Tests run: 4, Failures: 3, Errors: 0, Skipped: 0
```
`@ParameterizedTest` runs the method once per row of `@CsvSource`, and JUnit converts `"45"` to the `long` parameter for us, so one method gives three cases. They fail for the right reason: we always return 0. The argument order of `assertEquals` matters: expected first, actual second, which is why the message reads correctly. Swap them and every failure message lies to you. Notice `zeroSeconds` still passes (4 run, 3 failed).

Before I write the fix: how would you split "45s" into the number and the unit? Guess, then compare.

### Green
```java
package com.example;

import java.util.Map;

public class DurationParser {

    private static final Map<Character, Long> UNIT_SECONDS =
            Map.of('s', 1L, 'm', 60L, 'h', 3600L);

    public static long parse(String text) {
        String number = text.substring(0, text.length() - 1);
        char unit = text.charAt(text.length() - 1);
        return Long.parseLong(number) * UNIT_SECONDS.get(unit);
    }
}
```
```
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```
`substring` takes everything but the last character, `charAt` takes the last one, so "45s" becomes `"45"` and `'s'`. The map says how many seconds each unit is worth, so adding days later is one new entry, not a new `if`. One thing to remember for Round 5: `UNIT_SECONDS.get` returns `null` for an unknown unit, and unboxing that `null` into a `long` throws a `NullPointerException`.

### Refactor
Nothing worth changing yet. The map already does what an `if/else` chain would.

### Recap
`parse` now really parses: split off the unit, look it up, multiply. It handles one unit at a time; Round 4 will change that.

Progress:
- [x] 1 Skeleton 
- [x] 2 Single unit 
- [ ] 3 Empty input
- [ ] 4 Combined units
- [ ] 5 Invalid input
- [ ] 6 CLI

Next: Round 3, empty input. Want to try writing that test yourself? Hint: `assertThrows(IllegalArgumentException.class, () -> ...)` checks that the code inside the lambda throws.