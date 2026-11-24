In general,
position = len(string) / 2 - 1 [with the remainder discarded]
result = string[position] + string[position + 1]

# Step 4 Double-check relational operators.

Do we really want len(string) % 2 == 1? For example, when the length is 5, 5 % 2 is the remainder of the division 5 / 2, which is 1. In general, dividing an odd number by 2 leaves a remainder of 1. Therefore, our condition is correct.

# Step 5 Remove duplication.

Here is the statement that we have developed:

```
if len(string) % 2 == 1
    position = len(string) / 2 [with remainder discarded]
    result = string[position]
Else
    position = len(string) / 2 - 1 [with remainder discarded]
    result = string[position] + string[position + 1]
```

The first statement in each branch is almost identical. Could we make them the same? We can, if we adjust the position in the second branch:

```
if len(string) % 2 == 1
    position = len(string) / 2 [with remainder discarded]
    result = string[position]
Else
    position = len(string) / 2 [with remainder discarded]
    result = string[position - 1] + string[position]
```

Now we can move the duplicated computation outside the if statement:

```
position = len(string) / 2 [with remainder discarded]
if len(string) % 2 == 1
    result = string[position]
Else
    result = string[position - 1] + string[position]
```

# Step 6 Test both branches.

We will use a different set of strings for testing. For an odd-length string, consider "monitor". We get

```
position = len(string) / 2 + 7 / 2 + 3 [with remainder discarded]
result = string[3] = "t"
```

For the even-length string "monitors", we get

```
position = len(string) / 2 + 4
result = string[3] + string[4] = "it"
```

# Step 7 Assemble the if statement in Python.

Here's the completed code segment.

```
position = len(string) // 2
if len(string) % 2 == 1:
    result = string[position]
else :
    result = string[position - 1] + string[position]
```