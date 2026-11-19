# Listing 1.1 Python code for adding the first n natural numbers.

```
```python
def sum_first_naturals(n):
    if n == 1:
        return 1 # Base case
    else:
        return sum_first_naturals(n - 1) + n # Recursive case
```
```

Coding the function in other programming languages is also straightforward. Figure 1.7 shows equivalent code in several programming languages. Again, the resemblance between the codes and the function definition is apparent. Although the code in the book will be in Python, translating it to other programming languages should be fairly straightforward.

An important detail about the function in (1.5) and the associated codes is that they do not check if n > 0. This type of condition on an input parameter, which is specified in the statement of a problem or definition of a function, is known as a precondition. Programmers can assume that the preconditions always hold, and therefore do not have to develop code in order to detect or handle them.

# Listing 1.2 Alternative Python code for adding the first n natural numbers.

```
```python
def sum_first_naturals_2(n):
    if n == 1:
        return 1
    elif n == 2:
        return 3
    elif n % 2:
        return (3 * sum_first_naturals_2((n - 1) / 2)
                + sum_first_naturals_2(n + 1) / 2))
    else:
        return (3 * sum_first_naturals_2(n / 2)
                + sum_first_naturals_2(n / 2 - 1))
```
```

Listing 1.2 shows the recursive code associated with (1.6). The function uses a cascaded if statement in order to differentiate between the two base cases (lines 2–5) and the two recursive cases (lines 6–11), which each make two recursive calls to the defined Python function.

It is also straightforward to code a function that computes the n-th Fibonacci number by relying on the standard definition in (1.2). List-