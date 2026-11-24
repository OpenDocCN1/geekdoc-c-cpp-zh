# Which is equivalent to?

```
c = (a = b);
```

and assigns b's value to both a and c. (The assignment operator, therefore, groups from right to left.) Later we'll see other circumstances in which it can be useful to use the value of an assignment expression.

It's usually a matter of style whether you initialize a variable with an initializer in its declaration or with an assignment expression near where you first use it. That is, there's no particular difference between

```
int a = 10;
```

and

```
int a;
```

```
/* later... */
```

```
a = 10;
```

# Self Assessment Questions

+   16.In C, variable names are case sensitive. (True/False)

+   17.A variable name in C consists of letters, numbers and ______.

# 1.7 Summary

C is a general-purpose, structured programming language. Its instructions consist of terms that resemble algebraic expressions, augmented by certain English keywords such as if, else, for, do and while. C is characterized by the ability to write very concise source programs, due in part to the large number of operators included within the language.