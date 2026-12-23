# Lesson 6: Functions and modules

A function gives a reusable task a name. Parameters receive inputs; `return` gives a result back to the caller.

```python
def clean_name(name):
    """Remove surrounding spaces and standardize capitalization."""
    return name.strip().title()

user_name = clean_name("  asha  ")
print(user_name)
```

The text in triple quotes is a **docstring**. It documents the function and can be viewed with `help(clean_name)`. A function that only calls `print()` displays a result but does not return it. Without `return`, a function returns `None`.

Use defaults for optional arguments:

```python
def greet(name="friend"):
    return f"Hello, {name}!"
```

## Modules

A module is a Python file. Importing it makes its names available to another file. Code at the top level of a module runs when it is imported, so keep demonstrations behind this guard:

```python
def main():
    print("Program started")

if __name__ == "__main__":
    main()
```

Then `main()` runs when the file is launched directly, but not when another file imports it.

## Try it

1. Write a function that returns the area of a rectangle.
2. Write a function that returns the larger of two numbers.
3. Move one repeated calculation in an existing practice script into a function.

Related original examples: `funtion.py`, `module.py`, and `main.py`.
