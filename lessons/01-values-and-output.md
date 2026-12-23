# Lesson 1: Values, variables, and output

## What you will learn

A program stores values under names, checks their types, and displays results. Python chooses a value's type when you assign it.

## Core types

- `int`: whole numbers, such as `19`
- `float`: decimal numbers, such as `1.75`
- `str`: text in quotes, such as `"Zaid"`
- `bool`: `True` or `False`

```python
name = "Asha"
age = 19
height = 1.72
is_learning = True

print(name, age)
print(type(height))
```

`=` assigns a value. `type(value)` reports the value's type. Use names that explain their purpose: `age` is clearer than `a`.

## Printing and strings

`print()` displays values. An f-string puts expressions inside braces:

```python
name = "Asha"
age = 19
print(f"{name} is {age} years old.")
```

Use `\n` for a new line and `\t` for a tab. In `print()`, `sep` changes the separator between values and `end` changes what is printed after them.

## Comments

A single-line comment begins with `#`. Comments should explain why a step exists or what a learner should notice. Triple-quoted text is a string; use it as a docstring inside a module, class, or function rather than as a general multi-line comment.

## Try it

1. Create variables for a book title, page count, and whether you finished it.
2. Print a sentence with an f-string.
3. Use `type()` to inspect each value.

Related original examples: `var&datatype.py`, `comment&escapesequenece.py`.
