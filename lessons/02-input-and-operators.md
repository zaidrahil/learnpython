# Lesson 2: Input, conversion, and operators

## Input returns text

`input(prompt)` displays a prompt and returns the text the user enters. Convert that text before doing arithmetic.

```python
hours = float(input("Hours worked: "))
rate = float(input("Pay per hour: "))
weekly_pay = hours * rate
print(f"Weekly pay: {weekly_pay:.2f}")
```

Use `int()` for whole numbers and `float()` for decimal numbers. Invalid text raises `ValueError`; input validation is covered later.

## Arithmetic operators

| Operator | Meaning | Example |
|---|---|---|
| `+`, `-`, `*` | add, subtract, multiply | `8 * 3` |
| `/` | division | `8 / 3` |
| `//` | floor division | `8 // 3 == 2` |
| `%` | remainder | `8 % 3 == 2` |
| `**` | power | `2 ** 3 == 8` |

Comparison operators such as `==`, `!=`, `<`, and `>=` produce a Boolean. A single `=` assigns; `==` compares.

## Order of operations

Multiplication and division happen before addition and subtraction. Use parentheses to show the intended calculation:

```python
average = (first_score + second_score) / 2
```

## Try it

1. Ask for a rectangle's width and height; print its area.
2. Ask for a number of minutes and convert it to hours and remaining minutes using `//` and `%`.
3. Predict `17 // 5` and `17 % 5`, then check.

Related original examples: `inputi.py`, `typecasting.py`, `operators_demo.py`.
