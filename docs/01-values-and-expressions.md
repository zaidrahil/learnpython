# 1. Values and expressions

Python programs work with values. A variable is a name that refers to a value, and an expression combines values and operations to produce another value.

## Common built-in types

- `int`: whole numbers, such as `12`
- `float`: decimal numbers, such as `3.5`
- `str`: text, such as `"hello"`
- `bool`: either `True` or `False`

```python
age = 20
height_m = 1.72
name = "Asha"
is_student = True

print(type(age))
```

Python infers a variable's type from the value assigned to it. `type(value)` helps inspect that type.

## Input and conversion

`input()` always returns text. Convert it before doing numeric calculations:

```python
age = int(input("Age: "))
next_year = age + 1
print(next_year)
```

Use `int()`, `float()`, or `str()` when a conversion makes sense. Converting text such as `"twenty"` to an integer raises `ValueError`, so validate or handle uncertain input.

## Operators

Arithmetic operators include `+`, `-`, `*`, `/`, `//` (floor division), `%` (remainder), and `**` (power). Comparisons such as `>=` and `==` produce booleans. Use `==` to compare values; a single `=` assigns a value.

```python
minutes = 135
hours = minutes // 60
remaining_minutes = minutes % 60
print(hours, remaining_minutes)
```

## Practice

1. Read two numbers and print their sum and product.
2. Convert a temperature from Celsius to Fahrenheit using `F = C * 9 / 5 + 32`.
3. Predict the result of `17 // 5` and `17 % 5`, then run them.

Related examples: `var&datatype.py`, `typecasting.py`, `inputi.py`, and `operators_demo.py`.
