The obvious and traditional alternative is to declare d before the condition. However, this opens the scope (literally) for the use of d before its initialization or after its intended useful life:

```
```
     double d;
     // ...
     d2 = d;     // oops!
     // ...
     if (d = print(true)) {
                    left != d;
                    break;
     }
     // ...
     d = 2.0;    // two unrelated uses of d
```
```

In addition to the logical benefits of declaring variables in conditions, doing so also yields the most compact source code.

A declaration in a condition must declare and initialize a single variable or const.

# ## 9.5 Iteration Statements

A loop can be expressed as a for-, while-, or do-statement:

```
```
while( condition ) statement
do statement while( expression );
for (for-init-statement condition_opt ; expression_opt ) statement
for (for-declaration ; expression ) statement
```
```

A for-init-statement must be either a declaration or an expression-statement. Note that both end with a semicolon.

The statement of a for-statement (called the controlled statement or the loop body) is executed repeatedly until the condition becomes false or the programmer breaks out of the loop some other way (such as a break, a return, a throw, or a goto).

More complicated loops can be expressed as an algorithm plus a lambda expression (§11.4.2).

# ### 9.5.1 Range-for Statements

The simplest loop is a range-for-statement; it simply gives the programmer access to each element of a range. For example:

```
```
int sum(vector<int>& v)
{
  int s = 0;
  for (int x : v)
     s+=x;
  return s;
}
```
```