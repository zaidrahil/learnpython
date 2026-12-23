# Lesson 9: Small projects

A small project combines several earlier ideas. Build it in stages, and test each stage with a few inputs.

## Number guessing game

```python
import random

secret = random.randint(1, 20)
attempts = 0

while True:
    try:
        guess = int(input("Guess from 1 to 20: "))
    except ValueError:
        print("Enter a whole number.")
        continue

    attempts += 1
    if guess < secret:
        print("Too low.")
    elif guess > secret:
        print("Too high.")
    else:
        print(f"Correct in {attempts} attempts!")
        break
```

- `random.randint(1, 20)` chooses an integer including both endpoints.
- The loop repeats until the correct answer is found.
- The `try`/ `except` block handles non-numeric input.
- The conditions give feedback, and `break` ends the loop on a win.

## Improve it

Add a maximum number of guesses, ask whether the player wants another round, then save a high score. Keep each change small and explain what it changes.

Other project ideas from the original practice include a word-count tool, a tip calculator, and a treasure-choice game. Treat `tutlegame.py` as an optional extension: it imports `prettytable`, a third-party package.
