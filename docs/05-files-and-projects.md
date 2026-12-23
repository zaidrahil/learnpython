# 5. Files and small projects

Files let a program keep data after it exits. Use a context manager so Python closes a file even if an error occurs.

```python
with open("notes.txt", "w", encoding="utf-8") as file:
    file.write("First note\n")

with open("notes.txt", "r", encoding="utf-8") as file:
    contents = file.read()
print(contents)
```

Modes include `"r"` for reading, `"w"` for replacing or creating, and `"a"` for appending. Be careful with `"w"`: it replaces existing contents. A relative path is resolved from the program's current working directory.

## Build a small project

The calculator and game examples combine the core ideas:

1. Read and validate user input.
2. Keep calculations in small functions.
3. Use conditions to choose outcomes.
4. Use loops for repeated attempts.
5. Save persistent results only when the project needs them.

## Practice

1. Create a text file with one item per line, then read and print each item.
2. Improve a tip calculator so it rejects negative amounts.
3. Add a replay option to a guessing game.

Related examples: `io.py`, `tipcalc.py`, `tutlegame.py`, and `TRESUREHUNT.py`.
