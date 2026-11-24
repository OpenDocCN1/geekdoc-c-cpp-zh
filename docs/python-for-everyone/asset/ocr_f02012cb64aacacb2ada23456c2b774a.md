# Step 1 Describe what the function should do.

How do we deal with the choice between letter, digit, or special symbol? Of course, we could write three separate functions, but it is better if we can solve all three tasks with a single function. We could require a parameter, such as 1 for letter, 2 for digit, and 3 for special symbol. But stepping back a bit, we can supply a more general function that simply selects a random character from any set. Passing the string "abcdefghijklmnopqrstuvwxyz" generates a random lowercase letter. To get a random digit, pass the string "0123456789" instead. Now we know what our function should do. Given any string, it should return a random character in it.

# Step 2 Determine the function's "inputs".

The input is any string.

# Step 3 Determine the types of the parameter variables and the return value.

The input type is clearly a string, as is the return value. The function header will be:

```
def randomCharacter(characters) :
```

# Step 4 Write pseudocode for obtaining the desired result.

n = length of the input string, characters
r = a random integer between 0 and n - 1
return the substring of characters of length 1 that starts at r

# Step 5 Implement the function body.

Simply translate the pseudocode into Python:

```
def randomCharacter(characters) :
    n = len(characters)
    r = randint(0, n - 1)
    return characters[r]
```

# Step 6 Test your function.

Supply a program file for testing this function only:

```
from random import randint
def main() :
    for i in range(10) :
        print(randomCharacter("abcdef", end="")
    print()
def randomCharacter(characters) :
    n = len(characters)
    r = randint(0, n - 1)
    return characters[r]
main()
```

When you run this program, you might get an output such as
afcdfeefac
This confirms that the function works correctly.

# Repeat for the Second Helper Function

Finally, we implement the second helper function, which inserts a string containing a single character at a random location in a string.