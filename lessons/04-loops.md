# Lesson 4: Repeating work with loops

A loop repeats a block of code. Use `for` to visit each item or each value in a range. Use `while` when repetition depends on a condition.

## For and range

`range(start, stop, step)` includes `start` but excludes `stop`.

```python
for number in range(1, 4):
    print(number)  # 1, then 2, then 3

total = 0
for number in range(1, 101):
    total += number
print(total)
```

To visit both endpoints, choose a stop value one larger than the last desired number.

## While

A `while` loop continues as long as its condition is true. Change something inside the loop so the condition eventually becomes false.

```python
countdown = 3
while countdown > 0:
    print(countdown)
    countdown -= 1
print("Go!")
```

If the condition never becomes false, the loop does not stop. `break` exits a loop; `continue` skips the rest of the current iteration.

## Iterate over collections

`enumerate(items)` gives each item with its index:

```python
names = ["Asha", "Ravi"]
for index, name in enumerate(names, start=1):
    print(index, name)
```

A list comprehension builds a list from an iterable: `squares = [number ** 2 for number in range(1, 5)]`.

## Try it

1. Print the 1-to-10 multiplication table for a number.
2. Add all even numbers from 2 through 100.
3. Make a guessing game that gives “too high” or “too low” hints.

Related original examples: `loops.py`, `loopprob.py`, `day4.py`, and `day5.py`.
