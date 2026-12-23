# 3. Strings and collections

Collections store related values. Choose a collection based on how you need to access and change the data.

## Strings

A string is an immutable sequence of characters. Indexing starts at zero; slicing uses `text[start:stop]`, where `stop` is excluded. Common methods include `.lower()`, `.upper()`, `.strip()`, and `.split()`. Since strings are immutable, methods return new strings.

## Lists

Lists are ordered and mutable:

```python
scores = [80, 92, 75]
scores.append(88)
print(scores[0])
print(scores[1:3])
```

Use `len(scores)` for the number of items. Lists can contain different types, but a consistent type is often easier to work with.

## Dictionaries and sets

A dictionary maps unique keys to values. A set stores unique values without promising a meaningful order.

```python
student = {"name": "Asha", "score": 92}
student["score"] = 95
languages = {"Python", "MATLAB", "Python"}
print(languages)  # each value appears once
```

Use `dict.get(key, default)` when a key may be absent. Use membership, such as `"Python" in languages`, to test for an item.

## Practice

1. Count the number of words in a sentence with a dictionary.
2. Remove duplicate names by converting a list to a set.
3. Store three students and their scores, then print the highest score.

Related examples: `lists1.py`, `dictionary.py`, `sets.py`, and `stringengenergy.py`.
