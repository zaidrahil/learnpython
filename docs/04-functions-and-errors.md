# 4. Functions, modules, and errors

Functions package a task under a name so it can be reused and tested independently.

```python
def area_rectangle(width, height):
    """Return the area of a rectangle."""
    return width * height

area = area_rectangle(4, 3)
```

Parameters receive inputs. `return` sends a result back to the caller; `print` only displays a value. A function without an explicit return gives back `None`.

## Scope and modules

A variable created inside a function is local to that function. Pass values in as parameters and return results instead of relying on hidden global state. A module is a Python file that can be imported; for example, `import math` gives access to `math.sqrt(9)`.

## Exceptions

An exception reports a problem during execution. Catch only errors you can handle meaningfully:

```python
try:
    quantity = int(input("Quantity: "))
except ValueError:
    print("Enter a whole number.")
else:
    print(quantity * 2)
```

Avoid a bare `except:` because it also hides unexpected problems. Use `finally` for cleanup that must happen whether the operation succeeds or fails.

## Practice

1. Write a function that returns the larger of two numbers.
2. Move a repeated calculation from a project into a named function.
3. Add input validation to a number prompt and keep asking until input is valid.

Related examples: `funtion.py`, `module.py`, and `exceptionhandling.py`.
