---
name: TDD Plan
description: This skill should be used when the user wants to "plan a feature with TDD", "create a plan.md", "make a TDD plan", "write test plan", "plan this feature", "TDD 계획 세워줘", "plan.md 만들어줘", "이 기능 TDD로 계획해줘", or when a user describes a new feature or requirement and needs to break it down into incremental TDD test steps before implementation starts.
version: 1.1.0
---

# TDD Plan Skill

Create a `plan.md` file that breaks a feature down into small, incremental TDD steps following Kent Beck's Red→Green→Refactor cycle. Each step is a checkbox representing one failing test to write, ordered from simplest to most complex.

## Purpose

A good TDD plan prevents big-bang implementation. It forces thinking through the design in advance by asking: "What is the smallest test I can write first that adds value?" The plan drives the development session — each checkbox is one `go` cycle.

The plan should be designed so that completing all test cases achieves **at least 80% code coverage** for the feature being implemented.

## How to Create a plan.md

### Step 1: Understand the requirement

Read the codebase context relevant to the feature:
- Identify which modules, services, or components are involved
- Read 2-3 existing test files to understand the testing patterns and framework in use
- Do not assume a specific language or framework — discover it from the code

### Step 2: Plan for 80% coverage

Before writing test cases, think about what code paths exist:
- Happy paths (normal, expected inputs)
- Edge cases (empty input, boundary values, null/undefined)
- Error paths (invalid input, failed dependencies)
- Business rule validations

The test cases should collectively cover these paths to reach 80%+ coverage. If a path is intentionally excluded, note why.

### Step 3: Break into incremental test cases

Order tests from most fundamental to most complex:
1. Start with the simplest happy path (e.g., basic creation, basic retrieval)
2. Add boundary conditions one at a time
3. Add business rule validations
4. Add integration between components
5. Add error/edge cases last

Each test should:
- Be independently runnable
- Test exactly one behavior
- Build on the previous test's passing state

#### Anti-pattern: Do not write setter tests

Before finalizing the test list, filter out any test that only asserts a configuration or property value was set correctly. These are called **setter tests** — they verify what the developer wrote, not what the system does, so they add no safety net and break whenever the value is refactored.

Ask yourself: *"Does this test fail if the behavior is broken, or only if the value is changed?"* If the answer is "only if the value changes", drop it.

**Avoid tests like these:**
- `max file upload size is 10MB` — just verifies a config value
- `password minimum length is 8` — just verifies a number was typed
- `api base URL is set` — just verifies a config string was assigned

**Replace them with behavior tests instead:**
- Instead of asserting `max file upload size is 10MB`, upload a file that exceeds the limit and verify it is rejected with an appropriate error
- Instead of asserting `password minimum length is 8`, attempt registration with a 7-character password and verify validation fails
- Instead of asserting `api base URL is set`, make a request and verify it reaches the correct endpoint

The observable behavior — not the configuration — is what tests should protect.

### Step 4: Write plan.md

Format each test as a checkbox with a descriptive name and brief note of what it verifies.

```markdown
# Plan: [Feature Name]

## Overview
[1-2 sentences describing the feature and its business purpose]

## Coverage Strategy
[Brief note on which paths are covered and how 80% is expected to be reached]

## Test Cases

- [ ] [test name describing behavior] — [what this test proves]
- [ ] [next test] — [what it proves]
...
```

**Naming**: Match the naming style already used in the codebase (e.g., `shouldDoSomethingWhenCondition`, `test_something_when_condition`, `동작_상황_기대결과`). Discover the convention by reading existing tests.

**Granularity**: If a checkbox seems to require multiple unrelated assertions, split it.

### Step 5: Confirm with the user

Present the plan and ask: "이 순서로 진행할까요? 추가하거나 바꿀 테스트가 있나요?" (Does this order work? Any tests to add or change?)

## Example plan.md

```markdown
# Plan: User Registration Service

## Overview
Implement UserRegistrationService that validates and creates new user accounts.

## Coverage Strategy
Happy path + validation rules + duplicate check covers the main branches (~85% estimated).
Internal retry logic is excluded as it's handled by infrastructure.

## Test Cases

- [ ] register_validUser_returnsCreatedUser — basic happy path creates a user and returns it
- [ ] register_emptyEmail_throwsValidationError — empty email is rejected
- [ ] register_invalidEmailFormat_throwsValidationError — malformed email is rejected
- [ ] register_duplicateEmail_throwsConflictError — duplicate registration is rejected
- [ ] register_weakPassword_throwsValidationError — password below minimum strength is rejected
- [ ] register_validUser_passwordIsHashed — stored password must not be plain text
```

