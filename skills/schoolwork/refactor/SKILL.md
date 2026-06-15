---
name: refactor
version: 1.0.0
description: >-
  Refactor code for maximum readability while guaranteeing identical behavior.
  Simplifies complex logic, breaks down method chains ("train wrecks"), renames
  cryptic variables to meaningful ones, and splits "god functions" into smaller,
  focused helpers. Uses standard, student-friendly Python (avoids overly advanced
  or obscure language features) and does NOT touch cosmetic formatting (separator
  comments, alignment spaces, non-ASCII symbols). Use when improving the
  readability of working code without changing behavior or formatting.
---

# Refactor: Readability Refactoring

Refactor the target files by applying the following rules, in order.
Behavior must remain strictly identical — every change must be logically
equivalent to the original.

## Rules

### 1. Meaningful Variable Names
Variables must make sense and be descriptive.
- Avoid single-letter variables like `m` (use `message`), `d` (use `data`), etc.
- `msg` is acceptable but `message` is always better.
- Exceptions: Iterators in simple loops (`i`, `j`, `k`) or common math conventions (`x`, `y` for coordinates).

### 2. Simplify Logic & No "Train Wrecks"
Code must be highly readable.
- Break down deeply nested logic or massive method chains (e.g., `obj.get().filter().map().first()`) into distinct steps using intermediate variables.
- Keep conditionals simple.

### 3. No "God Functions"
Keep functions short and focused.
- If a function does too many things or is too long, extract the logic into smaller, well-named helper functions.

### 4. Student-Friendly Python (No "Dingueries")
Write straightforward, boring code.
- Avoid overly clever Python tricks (e.g., deeply nested list comprehensions, complex decorators, obscure `itertools` magic, or unreadable lambdas).
- Prioritize explicit `for` loops or simple logic that a beginner/student can easily read and understand.

## Workflow

1. If the user specifies files or a directory, work on those. Otherwise ask.
2. For each file:
   a. Read the file to understand the logic and spot variable names, god functions, and complex chains.
   b. Refactor logic, split functions, and rename variables for clarity.
   c. Apply all fixes with Edit.
3. After all edits, do a final review to ensure the behavior remains strictly identical.

## What NOT to change

- The underlying behavior or functionality of the code (all refactoring must be strictly logically equivalent).
- Cosmetic formatting: leave decorative separator comments, alignment spaces, and non-ASCII symbols untouched (that is the job of the `clean-code` skill).
- Accented letters in French or other natural language text.
- String content that is user-facing output.
</content>
</invoke>
