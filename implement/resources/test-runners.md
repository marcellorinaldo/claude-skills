# Test runners by language

Use this at kickoff to find (or set up) the test framework, and during rounds to run either one test (Red) or the whole suite (Green, Refactor).

Always prefer what the project already uses. Check the project's own scripts first (`package.json` "test" script, `Makefile`, `justfile`, CI config in `.github/workflows/` or `Jenkinsfile`), because those encode flags and environment the team relies on.

Keep output readable for the user: use quiet or compact reporters, and trim the shown output to the lines that matter (the failing assertion, or the final "N passed" line).

## Contents

- Python
- JavaScript / TypeScript
- Go
- Rust
- Java / Kotlin
- C# / .NET
- Ruby
- PHP
- Swift
- Anything else

## Python (pytest)

- **Detect**: `pytest.ini`, `[tool.pytest.ini_options]` in `pyproject.toml`, `conftest.py`, `tests/` folder, files named `test_*.py`.
- **All tests**: `pytest -q`
- **One test**: `pytest -q tests/test_x.py::test_name` (or `-k "part_of_name"`)
- **Bootstrap**: `pip install pytest`, then a file `test_<module>.py` with a `def test_...():` function. No config needed.
- If the project uses `unittest` instead: `python -m unittest -v`, single test `python -m unittest tests.test_x.TestClass.test_name`.

## JavaScript / TypeScript

- **Detect**: the `"test"` script in `package.json`; `vitest.config.*`, `jest.config.*`; files `*.test.js|ts` or `*.spec.js|ts`.
- **All tests**: `npm test` (respect the project script). Vitest directly: `npx vitest run`. Jest: `npx jest`.
- **One test**: `npx vitest run -t "name"` / `npx jest -t "name"`, or pass the file path.
- **Bootstrap (Vitest, works for JS and TS)**: `npm init -y && npm install -D vitest`, add `"test": "vitest run"` to `package.json`, write `sum.test.js` using `import { test, expect } from "vitest"`.
- **Zero-dependency option**: Node's built-in runner, `node --test`, with `import test from "node:test"` and `import assert from "node:assert/strict"`.

## Go

- **Detect**: `go.mod`, files `*_test.go`.
- **All tests**: `go test ./...`
- **One test**: `go test -run TestName ./path/to/pkg` (`-run` takes a regex)
- **Bootstrap**: nothing to install. Create `x_test.go` in the same package with `func TestX(t *testing.T)`.
- Verbose output when teaching: `go test -v -run TestName ./...`

## Rust

- **Detect**: `Cargo.toml`; `#[cfg(test)] mod tests` blocks or a `tests/` folder.
- **All tests**: `cargo test`
- **One test**: `cargo test test_name` (substring match)
- **Bootstrap**: nothing to install. Add a `#[cfg(test)] mod tests { use super::*; #[test] fn ... }` block at the bottom of the file.
- First Red is often a compile error; add a stub with `todo!()` or a dummy return to get a real assertion failure.

## Java / Kotlin

- **Detect**: `pom.xml` (Maven) or `build.gradle(.kts)` (Gradle); `src/test/java` or `src/test/kotlin`.
- **All tests**: `mvn test` / `./gradlew test`
- **One test**: `mvn test -Dtest=ClassName#methodName` / `./gradlew test --tests "ClassName.methodName"`
- **Bootstrap**: JUnit 5 (`org.junit.jupiter`) as a test dependency. Kotlin projects can use JUnit 5 too, or Kotest.

## C# / .NET

- **Detect**: `*.csproj` test projects referencing xUnit, NUnit or MSTest; `*.sln`.
- **All tests**: `dotnet test`
- **One test**: `dotnet test --filter "FullyQualifiedName~MethodName"`
- **Bootstrap**: `dotnet new xunit -o MyProject.Tests`, then `dotnet add MyProject.Tests reference MyProject`.

## Ruby

- **Detect**: `spec/` with `*_spec.rb` (RSpec) or `test/` with `*_test.rb` (Minitest); `Gemfile`.
- **All tests**: `bundle exec rspec` / `bundle exec rake test`
- **One test**: `bundle exec rspec spec/x_spec.rb:12` (line number) / `ruby -Itest test/x_test.rb -n test_name`
- **Bootstrap**: Minitest ships with Ruby; for RSpec, `gem install rspec && rspec --init`.

## PHP

- **Detect**: `phpunit.xml(.dist)`, `tests/`, `composer.json` with phpunit; Pest uses `tests/Pest.php`.
- **All tests**: `vendor/bin/phpunit` (or `vendor/bin/pest`)
- **One test**: `vendor/bin/phpunit --filter testName`
- **Bootstrap**: `composer require --dev phpunit/phpunit`.

## Swift

- **Detect**: `Package.swift` with a test target; `Tests/` folder.
- **All tests**: `swift test`
- **One test**: `swift test --filter TestClass/testMethod`

## Anything else

If the language or framework isn't listed: look at the CI config and README for the test command, or ask the user. If there is truly no test tooling and adding it would be heavy, it is fine to fall back to verify mode for the whole build. Say so at kickoff and explain why.