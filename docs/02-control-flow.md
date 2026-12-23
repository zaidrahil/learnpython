# 2. Decisions and repetition

Control flow chooses which statements run and how often they run.

## Conditions

An `if` statement runs a block when its condition is true. `elif` checks another condition when earlier conditions were false; `else` handles the remaining cases.

```python
score = 72
if score >= 80:
    grade = "strong"
elif score >= 50:
    grade = "pass"
else:
    grade = "retry"
print(grade)
```

Indentation defines each block. Conditions can combine comparisons with `and`, `or`, and `not`. Prefer clear comparisons and parenthesize combined conditions when that improves readability.

## Loops

Use `for` when iterating through items or a known range. Use `while` when repetition depends on a condition that changes during the loop.

```python
for number in range(1, 4):
    print(number)

attempts = 0
while attempts < 3:
    attempts += 1
```

`range(start, stop)` includes `start` but excludes `stop`. A `while` loop must make progress toward a false condition, or it may never finish. `break` exits a loop; `continue` skips to its next iteration.

## Practice

1. Print whether a number is positive, negative, or zero.
2. Add numbers from 1 through 100 with a loop.
3. Write a three-attempt guessing game and report whether the player won.

Related examples: `condition.py`, `condtionalstate.py`, `loops.py`, and `loopprob.py`.
