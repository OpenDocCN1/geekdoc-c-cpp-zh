Note that the 'elif' on line 5 only gets executed by the Python interpreter if the previous 'if' on line 3 doesn't match. But what happens if we use a plain 'if' on line 5 instead of 'elif'? Well, it would always be executed – regardless of what happens before, because it starts a new 'if' block. So if the score was 80, then both 'if' operations on lines 3 and 5 would match, and the grade would end up being 'B' as that's the most recent 'if' statement. But by using 'elif' instead, we make sure that the minimum of 50 for 'A' have already been tested for, so by line 5's 'elif' we know the score is definitely 49 or smaller.

# Case-insensitive text comparisons

Earlier in this section we performed a few comparisons of text strings – such as in line 6 of Listing 17. But one thing we didn't check for is the case, i.e. whether or not upper- or lower-case characters have been entered. If we change line 2 so that 'Bob' becomes 'bob' all lower case, then it won't match the comparison on line 6, and line 7 won't be executed. Python is very picky about case in situations like this, so we have to be careful.

However, there's a solution. During the 'if' comparison, we can use a lower-case version of the 'name' variable and compare that with the lower-case 'bob' string, like so:

```
if name.lower() == "bob":
```

This 'lower()' bit that we add on to the 'name' variable is called a method, and we'll explore methods later in the book. But for now, just be aware that it temporarily generates a lower-case string based on the contents of 'name' for comparison (without changing the contents of the variable permanently!).

So whether the user entered 'Bob', 'BOB' or 'Bob', for the sake of this 'if' comparison the user has entered 'bob'. This gives us something easy to check against – an all-lower-case string – so that we don't have to perform separate checks for every combination of 'Bob', 'bOb' etc.

![](bbox=[0.51, 0.06, 0.94, 0.93])