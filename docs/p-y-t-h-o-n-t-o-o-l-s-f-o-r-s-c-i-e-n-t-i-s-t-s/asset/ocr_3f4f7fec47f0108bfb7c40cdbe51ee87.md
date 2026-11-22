The following comments state the obvious and clutter the code without adding much value, as the code itself is easy to understand:

```
# As Step 1, enter the mass of the object.
mass = 549
# As Step 2, enter the acceleration of the object.
acceleration = 42
# As Step 3, calculate Force.
force = mass * acceleration
```

The cryptic inline comment that follows was probably meant as a temporary reminder, but the coder forgot to remove it so now it adds confusion rather than clarity.

```
acceleration = 42 # Intermediate for now.
```

Along these lines, comments that contradict the code are worse than no comments at all. Consequently, you should keep comments up to date and address any code changes. This is difficult to do in practice and is a good argument for limiting the number of comments to those that are strictly necessary.

You can find the official Python guidelines for comments in the PEP8 Style Guide for Python at https://pep8.org/. Most of this content will be summarized in the sections that follow.

# Single-Line Comments

A comment will often occupy a single line and summarize some code that follows, like this:

```
# Use Cartesian product to generate permutations with repetition.
for perm in product([0, 1, 2, 3, 4, 5, 6, 7, 8, 9], repeat=len(combo)):
```

Because users might not be familiar with the product function from the built-in itertools module, the comment saves them the effort of looking it up.

When writing single-line comments, you should insert a single space after the hash mark and use complete sentences with periods. If the comment contains multiple sentences, each period should be followed by two spaces. Comments should start with capital letters unless the first word is an identifier that begins in lowercase.

Additionally, all comments should be indented to the same level as the code they address. For example, because matter can't reach or exceed the speed of light (c), the following comment explains the purpose of reassigning the velocity variable to the speed of light minus 0.000001:

```
if velocity > c:
    # Don't let the ship reach light speed.
    velocity = C - 0.000001
```

Because the referenced variable assignment occurs within the if statement block, the comment is indented four spaces.