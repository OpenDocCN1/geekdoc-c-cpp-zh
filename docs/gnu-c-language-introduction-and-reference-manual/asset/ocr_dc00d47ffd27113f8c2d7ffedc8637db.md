Executing ‘continue;’ skips the loop body but it does not skip the advance expression, p++.

We could also write it like this:

```
for (;;p; ++p)
{
    /* Exit if we have reached a newline. */
    if (*p == '\n')
        break;
    /* Pay no attention to spaces. */
    if (*p == ' ')
    {
        /* Operate on the next character. */
        ...
    }
}
```

The advantage of using continue is that it reduces the depth of nesting.

Contrast continue with the break statement. See Section 19.6.3 [Break Statement], page 105.

# 19.7. switch Statement

The switch statement selects code to run according to the value of an expression. The expression, in parentheses, follows the keyword switch. After that come all the cases to select among, inside braces. It looks like this:

```
switch (selector)
{
    cases...
}
```

A case can look like this:

```
case value:
    statements
    break;
```

which means “come here if selector happens to have the value value,” or like this (a GNU C extension):

```
case rangestart ... rangeend:
    statements
    break;
```

which means “come here if selector happens to have a value between rangestart and rangeend (inclusive).” See Section 19.10 [Case Ranges], page 112.

The values in case labels must reduce to integer constants. They can use arithmetic, and enum constants, but they cannot refer to data in memory, because they have to be computed at compile time. It is an error if two case labels specify the same value, or ranges that overlap, or if one is a range and the other is a value in that range.

You can also define a default case to handle “any other value,” like this:

```
default:
```