---
name: tdd
description: Implement a feature using strict Red-Green-Refactor TDD. Use when the user asks to build, add, or fix something.
argument-hint: <feature or task description>
---

## Step 1 — Plan

Before writing any code, analyse the task and write out the full test list as pending (skipped/todo) tests. Do not implement any of them yet. Show the user the list and confirm before proceeding.

## Step 2 — Red-Green-Refactor (one test at a time)

Pick the next pending test and work through the full cycle:

### Red
- Unskip the next test and write its assertion.
- Run the tests. The new test **must fail**. If it passes immediately, the test is wrong — fix it before continuing.
- Report: what the test asserts and why it is the right next step.

### Green
- Write the **minimum code** to make the failing test pass.
- Hard-coded values, if-statements, duplication — all acceptable. The only goal is a passing test.
- Run the tests. All tests must be green before moving on.
- Report: exactly what was changed and nothing else.

### Refactor
- Now make the code production-ready: remove duplication, replace hard-coded values, improve naming and structure.
- Run the tests after every change. They must stay green throughout.
- Report: what was cleaned up and why.

Then move to the next pending test and repeat from Red.

## Rules

- Never write implementation code before a failing test exists.
- Never unskip more than one test at a time.
- Never combine Green and Refactor — messy code that passes is a valid Green step.
- Test names must describe behaviour, not implementation details.

## Task

$ARGUMENTS
