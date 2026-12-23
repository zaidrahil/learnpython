# Lesson 3: Decisions with conditions

An `if` statement runs code only when its condition is true. Use `elif` for another condition and `else` for the remaining cases. Indentation marks each block.

```python
score = int(input("Score from 0 to 100: "))

if score >= 80:
    result = "great"
elif score >= 50:
    result = "pass"
else:
    result = "try again"

print(result)
```

Conditions can combine comparisons with `and`, `or`, and `not`. For example, `0 <= score <= 100` checks that a score is in range. Use parentheses when a longer condition needs clarification.

## A common pitfall

Check the most specific cases first. In an age-price example, test the free age range before the general adult range; otherwise the general range can catch it first.

```python
age = 50
if age < 12:
    price = 12
elif 45 <= age <= 55:
    price = 0
else:
    price = 15
```

## Try it

1. Ask for a number and report whether it is positive, negative, or zero.
2. Ask for a year and decide whether it is a leap year: divisible by 400, or divisible by 4 but not by 100.
3. Validate that an entered score is between 0 and 100.

Related original examples: `condition.py`, `condtionalstate.py`.
