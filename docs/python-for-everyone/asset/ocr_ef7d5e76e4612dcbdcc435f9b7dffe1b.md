The compiler will not report this as an error. Instead, the special value None will be returned from the function. A correct implementation is:

```
def cubeVolume(sideLength) :
    if sideLength < 0:
        return sideLength ** 3
    else:
        return 0
```

Some programmers dislike the use of multiple return statements in a function. You can avoid multiple returns by storing the function result in a variable that you return in the last statement of the function. For example:

```
def cubeVolume(sideLength) :
    if sideLength >= 0:
        volume = sideLength ** 3
    else:
        volume = 0
    return volume
```

See ch05/earthquake.py in your source code for a complete program that demonstrates a function that returns a value.

![](bbox=[0.08, 0.38, 0.22, 0.48])

+   13. Suppose we change the body of the cubeVolume function to
+   if sideLength < 0 :
+       return 0
+   return sideLength ** 3
+   How does this function differ from the one described in this section?

+   14. What does this function do?
+   def mystery (n) :
+       if n % 2 == 0 :
+           return True
+       else :
+           return False

+   15. Implement the mystery function of Self Check 14 with a single return statement.

# Practice It

Now you can try these exercises at the end of the chapter: R5.12, P5.20.

# Special Topic 5.1 Using Single-Line Compound Statements

Compounds statements in Python are generally written across several lines. The header is on one line and the body on the following lines, with each body statement indented to the same level. When the body contains a single statement, however, compound statements may be written on a single line. For example, instead of constructing the following if statement:

![](bbox=[0.08, 0.72, 0.22, 0.8])

```
if digit == 1 :
    return "one"
```

you can use the special single-line form because the body contains a single statement

```
if digit == 1 : return "one"
```

This form can be very useful in functions that select a single value from among a collection and return it. For example, the single-line form used here

```
if digit == 1 : return "one"
if digit == 2 : return "two"
if digit == 3 : return "three"
```