# 5.1.4 Python Random Number Functions

The random module in Python provides a number of functions for generating random numbers and selecting random elements from a list or other data structure. Here's a table of some of the most commonly used functions:

# Table 5.3: random number functions

| Function | Description |
| :--- | :--- |
| random.random() | Returns a random float between 0 and 1. |
| random.randint(a, b) | Returns a random integer between a and b (inclusive). |
| random.randrange(start, stop, step) | Returns a randomly selected element from range(start, stop, step) |
| random.uniform(a, b) | Returns a random float between a and b. |
| random.triangular(low, high, mode) | Return a random float in the range [low, high] where the mode argument defaults to the midpoint between the bounds, giving a symmetric distribution. |
| random.choice(sequence) | Selects a random element from a non-empty sequence. |
| random.choices(population, k=1) | Select k random elements from a given population with replacement |
| random.sample(population, k) | Select k unique random elements from a given population without replacement |
| random.shuffle(sequence) | Shuffles elements in a sequence in place. |

Here's an example of how you can use some of these functions to generate random numbers:

# Code 5.4: Illustration to random numbers

```
```python
import random
# Generate a random float between 0 and 1
print(random.random())
# Generate a random integer between 1 and 10
print(random.randint(1, 10))
# Generate a random float between 2 and 4
print(random.uniform(2, 4))
```
```