
```c
while (list)
{
    /* Process all the elements in this node's vector,
       stopping when we reach one that is null.  */
    for (i = 0; i < list->length; i++)
    {
        /* Null element terminates this node's vector.  */
        if (list->contents[i] == NULL)
            /* Exit the for loop.  */
            break;
        /* Operate on the next element.  */
        process_element (list->contents[i]);
    }

    list = list->next;
}
```

The only way in C to exit from an outer loop is with goto (see Section 19.12 [goto Statement], page 113).

### 19.6.4 for Statement

A for statement uses three expressions written inside a parenthetical group to define the reiteration of the loop. The first expression says how to prepare to start the loop. The second says how to test, before each iteration, whether to continue looping. The third says how to advance, at the end of an iteration, for the next iteration. All together, it looks like this:

```c
for (start; continue-test; advance)
    body
```

The first thing the for statement does is compute start. The next thing it does is compute the expression continue-test. If that expression is false (zero), the for statement finishes immediately, so body is executed zero times.

However, if continue-test is true (nonzero), the for statement executes body, then advance. Then it loops back to the not-quite-top to test continue-test again. But it does not compute start again.

### 19.6.5 Example of for

Here is the for statement from the iterative Fibonacci function:

```c
int i;
for (i = 1; i < n; ++i)
    /* If n is 1 or less, the loop runs zero times,  */
    /* since i < n is false the first time.  */
    {
    /* Now last is fib (i)
       and prev is fib (i - 1).  */
    /* Compute fib (i + 1).  */
int next = prev + last;
/* Shift the values down. */
prev = last;
last = next;
/* Now last is fib (i + 1)
   and prev is fib (i).
   But that won't stay true for long,
   because we are about to increment i. */
}
```

In this example, start is i = 1, meaning set i to 1. continue-test is i < n, meaning keep repeating the loop as long as i is less than n. advance is i++, meaning increment i by 1. The body is a block that contains a declaration and two statements.

### 19.6.6 Omitted for-Expressions

A fully-fleshed for statement contains all these parts,

```c
for (start; continue-test; advance)
body
```

but you can omit any of the three expressions inside the parentheses. The parentheses and the two semicolons are required syntactically, but the expressions between them may be missing. A missing expression means this loop doesn't use that particular feature of the for statement.

Instead of using start, you can do the loop preparation before the for statement: the effect is the same. So we could have written the beginning of the previous example this way:

```c
int i = 0;
for ( ; i < n; ++i)
```

instead of this way:

```c
int i;
for (i = 0; i < n; ++i)
```

Omitting continue-test means the loop runs forever (or until something else causes exit from it). Statements inside the loop can test conditions for termination and use 'break;' to exit. This is more flexible since you can put those tests anywhere in the loop, not solely at the beginning.

Putting an expression in advance is almost equivalent to writing it at the end of the loop body; it does almost the same thing. The only difference is for the continue statement (see Section 19.6.8 [continue Statement], page 108). So we could have written this:

```c
for (i = 0; i < n;)
{
...
++i;
}
```

instead of this:

```c
for (i = 0; i < n; ++i)
{
} ...
```

The choice is mainly a matter of what is more readable for programmers. However, there is also a syntactic difference: `advance` is an expression, not a statement. It can't include loops, blocks, declarations, etc.

### 19.6.7 for-Index Declarations

You can declare loop-index variables directly in the _start_ portion of the `for`-loop, like this:

```c
for (int i = 0; i < n; ++i)
{
... 
}
```

This kind of _start_ is limited to a single declaration; it can declare one or more variables, separated by commas, all of which are the same _basetype_ (`int`, in this example):

```c
for (int i = 0, j = 1, *p = NULL; i < n; ++i, ++j, ++p)
{
... 
}
```

The scope of these variables is the `for` statement as a whole. See Section 20.1 [Variable Declarations], page 119, for an explanation of _basetype_.

Variables declared in `for` statements should have initializers. Omitting the initialization gives the variables unpredictable initial values, so this code is erroneous.

```c
for (int i; i < n; ++i)
{
... 
}
```

### 19.6.8 continue Statement

The `continue` statement looks like `continue;`, and its effect is to jump immediately to the end of the innermost loop construct. If it is a `for`-loop, the next thing that happens is to execute the loop’s _advance_ expression.

For example, this loop increments `p` until the next null character or newline, and operates (in some way not shown) on all the characters in the line except for spaces. All it does with spaces is skip them.

```c
for (; *p; ++p)
{
/* End loop if we have reached a newline. */
if (*p == '\n')
break;
/* Pay no attention to spaces. */
if (*p == ' ')
continue;
/* Operate on the next character. */
... 
}
```

Executing `continue;` skips the loop body but it does not skip the advance expression, p++.

We could also write it like this:

```c
for (;; ++p)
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

## 19.7. switch Statement

The switch statement selects code to run according to the value of an expression. The expression, in parentheses, follows the keyword switch. After that come all the cases to select among, inside braces. It looks like this:

```c
switch (selector)
{
    cases...
}
```

A case can look like this:

```c
case value:
    statements
    break;
```

which means “come here if selector happens to have the value value,” or like this (a GNU C extension):

```c
case rangestart ... rangeend:
    statements
    break;
```

which means “come here if selector happens to have a value between rangestart and rangeend (inclusive).” See Section 19.10 [Case Ranges], page 112.

The values in case labels must reduce to integer constants. They can use arithmetic, and enum constants, but they cannot refer to data in memory, because they have to be computed at compile time. It is an error if two case labels specify the same value, or ranges that overlap, or if one is a range and the other is a value in that range.

You can also define a default case to handle “any other value,” like this:

```c
default:
    statements
    break;
```

If the switch statement has no default: label, then it does nothing when the value matches none of the cases.

The brace-group inside the switch statement is a block, and you can declare variables with that scope just as in any other block (see Section 19.4 [Blocks], page 103). However, initializers in these declarations won't necessarily be executed every time the switch statement runs, so it is best to avoid giving them initializers.

break; inside a switch statement exits immediately from the switch statement. See Section 19.6.3 [break Statement], page 105.

If there is no break; at the end of the code for a case, execution continues into the code for the following case. This happens more often by mistake than intentionally, but since this feature is used in real code, we cannot eliminate it.

**Warning:** When one case is intended to fall through to the next, write a comment like 'falls through' to say it's intentional. That way, other programmers won't assume it was an error and "fix" it erroneously.

Consecutive case statements could, pedantically, be considered an instance of falling through, but we don't consider or treat them that way because they won't confuse anyone.

## 19.8 Example of switch

Here's an example of using the switch statement to distinguish among characters:

```c
struct vp { int vowels, punct; };

struct vp
count_vowels_and_punct (char *string)
{
  int c;
  int vowels = 0;
  int punct = 0;
  /* Don't change the parameter itself.  */
  /* That helps in debugging.  */
  char *p = string;
  struct vp value;

  while (c = *p++)
    switch (c)
      {
      case 'y':
      case 'Y':
        /* We assume y_is_consonant will check surrounding
           letters to determine whether this y is a vowel.  */
        if (y_is_consonant (p - 1))
          break;

      /* Falls through  */
```
