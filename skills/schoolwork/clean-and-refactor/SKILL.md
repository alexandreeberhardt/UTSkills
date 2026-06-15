---
name: clean-and-refactor
version: 2.0.0
description: >-
  Clean cosmetic formatting and refactor code for maximum readability. Removes
  decorative separator comments, visual alignment spaces, and non-keyboard
  symbols; simplifies complex logic, breaks down method chains ("train wrecks"),
  renames cryptic variables to meaningful ones, and splits "god functions" into
  smaller, focused helpers. Uses standard, student-friendly Python (avoids overly
  advanced or obscure language features); behavior must remain strictly
  identical. Use when preparing student code for submission and you want both
  cosmetic cleanup and readability refactoring in one pass.
---

# CleanCode: Readability & Cosmetic Cleanup

Clean and refactor the target files by applying the following rules, in order.

## Rules

### 1. Decorative separator comments
Remove lines that are only decoration, keeping the label if there is one.

Before:
```python
# ──────────────────────────────────────────────────────────────────────────────
# Dataset
# ──────────────────────────────────────────────────────────────────────────────
```
After:
```python
# Dataset
```

Single-line decorative comments with no label are deleted entirely.

### 2. Non-keyboard symbols
Replace with plain ASCII:

| Symbol | Replace with |
|--------|-------------|
| `→`    | `->`        |
| `–`    | `-`         |
| `…`    | `...`       |
| `✓`    | (remove)    |
| any other non-ASCII symbol in comments or strings | closest ASCII equivalent or remove |

Do NOT touch accented letters in natural language text (é, à, ç, etc.) — those are valid keyboard characters in French and other languages.

### 3. Alignment spaces in comments and docstrings
Remove extra spaces inserted only to align columns vertically.

Before:
```python
ap.add_argument("--epochs",      type=int,   default=10)
ap.add_argument("--lr",          type=float, default=1e-3)
```
After:
```python
ap.add_argument("--epochs", type=int, default=10)
ap.add_argument("--lr", type=float, default=1e-3)
```

Before:
```python
    x : LongTensor de forme (window_size,)   - tokens en entrée
    y : int                                  - token cible
```
After:
```python
    x : LongTensor de forme (window_size,) - tokens en entrée
    y : int - token cible
```

Same rule applies to inline comments:
```python
emb = self.embedding(x)                 # (batch, seq_len, embed_dim)
```
becomes:
```python
emb = self.embedding(x) # (batch, seq_len, embed_dim)
```

### 4. Alignment spaces in variable assignments
Remove extra spaces used to align `=` signs across multiple lines.

Before:
```python
train_ds = SchedSwitchDataset(train_seqs, window_size)
val_ds   = SchedSwitchDataset(val_seqs,   window_size)
test_ds  = SchedSwitchDataset(test_seqs,  window_size)
```
After:
```python
train_ds = SchedSwitchDataset(train_seqs, window_size)
val_ds = SchedSwitchDataset(val_seqs, window_size)
test_ds = SchedSwitchDataset(test_seqs, window_size)
```

### 5. Meaningful Variable Names
Variables must make sense and be descriptive.
- Avoid single-letter variables like `m` (use `message`), `d` (use `data`), etc.
- `msg` is acceptable but `message` is always better.
- Exceptions: Iterators in simple loops (`i`, `j`, `k`) or common math conventions (`x`, `y` for coordinates).

### 6. Simplify Logic & No "Train Wrecks"
Code must be highly readable.
- Break down deeply nested logic or massive method chains (e.g., `obj.get().filter().map().first()`) into distinct steps using intermediate variables.
- Keep conditionals simple.

### 7. No "God Functions"
Keep functions short and focused.
- If a function does too many things or is too long, extract the logic into smaller, well-named helper functions.

### 8. Student-Friendly Python (No "Dingueries")
Write straightforward, boring code.
- Avoid overly clever Python tricks (e.g., deeply nested list comprehensions, complex decorators, obscure `itertools` magic, or unreadable lambdas).
- Prioritize explicit `for` loops or simple logic that a beginner/student can easily read and understand.

## Workflow

1. If the user specifies files or a directory, work on those. Otherwise ask.
2. For each file:
   a. Read the file to understand the logic and spot variable names, god functions, and complex chains.
   b. Refactor logic, split functions, and rename variables for clarity.
   c. Grep for non-ASCII characters to find symbols to fix.
   d. Grep for the `──` pattern to find separator comments.
   e. Clean up alignment and decorative spaces visually.
   f. Apply all fixes with Edit.
3. After all edits, do a final review to ensure the behavior remains strictly identical.

## What NOT to change

- The underlying behavior or functionality of the code (all refactoring must be strictly logically equivalent).
- Accented letters in French or other natural language text.
- Intentional ASCII art that is part of the program output (e.g. `print("===")`).
- String content that is user-facing output, unless it contains a non-keyboard symbol.
