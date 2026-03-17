---
name: TDD
description: This skill should be used when the user says "go", "다음 테스트", "next test", "go 해줘", "계속해줘", "tdd 진행해줘", or when the user wants to execute the next step in plan.md following the TDD Red→Green→Refactor cycle. Triggers whenever the user wants to advance through a TDD plan one test at a time.
version: 1.1.0
---

# TDD Execution Skill

Execute one TDD cycle: find the next unchecked test in `plan.md`, write the failing test, implement the minimum code to make it pass, refactor if needed, then mark it done.

## The Cycle (Red → Green → Refactor)

```
Red    → Write a failing test (and confirm it fails)
Green  → Write the minimum code to make it pass
Refactor → Clean up without changing behavior
Commit → Commit with a clear message
```

Never skip ahead. Never write code before the test exists. Never write more code than the failing test demands.

## Coverage Goal

**Target: 80% code coverage** across the codebase. After each Green phase, check if coverage is being maintained. If coverage drops below 80%, add missing tests before moving to the next plan item.

## Step-by-Step Execution

### 1. Find the next test

Read `.claude/plan.md`. Find the first unchecked checkbox (`- [ ]`). This is the target.

If no unchecked tests remain, check overall code coverage. If coverage is below 80%, identify uncovered paths and add tests. Then tell the user: "모든 테스트가 완료되었습니다! 🎉" and stop.

### 2. Write the failing test (Red)

Write the test first using the project's existing test framework and conventions. Discover these by reading existing test files — do not assume a specific framework.

The test should:
- Be placed in the appropriate test directory (follow the project's existing structure)
- Use the same test framework already in use (Jest, pytest, JUnit, Kotest, RSpec, etc.)
- Follow BDD structure where applicable (given/when/then or arrange/act/assert)
- Have a name matching the plan.md entry
- Test exactly one behavior

**Run the tests** to confirm the new test fails. If it passes without implementation, the test is wrong — fix it.

### 3. Implement the minimum (Green)

Write the simplest code that makes the failing test pass — nothing more. Resist adding logic for tests not yet written.

**Run all tests**. All must pass. If existing tests break, fix the regression before proceeding.

After the test passes, check code coverage. Note if coverage is trending toward 80%.

### 4. Refactor (still Green)

Only after tests pass, consider:
- Is there duplication to remove?
- Is the intent clear from the names and structure?
- Is a function too long or doing too much?

Apply **Tidy First**: separate structural changes from behavioral changes.
- **Structural**: rename, extract function, move code — tests pass before and after
- **Behavioral**: new logic or changed logic

If both are needed: do structural first, commit, then behavioral.

**Run tests again** after any refactor.

### 5. Commit

Commit only when:
- ALL tests pass
- Code coverage is not declining
- The change is a single logical unit

Structural and behavioral changes go in **separate commits**.

### 6. Mark done and report

Update `.claude/plan.md`: change `- [ ]` to `- [x]` for the completed test.

Report to the user:
```
✅ [test name] 완료

다음: [next unchecked test name]
남은 테스트: N개
```

Then stop and wait. Do not proceed to the next test unless the user says "go" again.

## Tidy First Rules

When a refactor requires both structural and behavioral changes:

1. First: make structural changes only (rename, extract, reorganize)
2. Run tests → confirm still green
3. Commit as "structural: ..."
4. Then: make behavioral changes
5. Run tests → confirm green
6. Commit as "behavioral: ..."

Never mix structural and behavioral in one commit.

## Adapting to the Project

Before writing the first test, read 2-3 existing test files to understand:
- Which test framework is used
- How tests are organized (file naming, directory structure)
- What style of assertions are used
- Whether mocks/stubs are used and how

Match that style exactly. Do not introduce new frameworks or patterns.

## Common Mistakes to Avoid

- Writing the implementation before the test → always Red first
- Writing extra code "just in case" → only what the current test needs
- Mixing multiple behaviors in one test → one concept per test
- Committing with failing tests → always Green before commit
- Skipping the refactor consideration → ask "is this clean?" after Green
- Ignoring coverage → keep an eye on the 80% target throughout
