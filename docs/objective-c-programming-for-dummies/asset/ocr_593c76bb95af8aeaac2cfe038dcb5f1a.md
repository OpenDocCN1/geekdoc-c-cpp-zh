| Operator | What it Does |
|---|---|
| ! | NOT |
| && | Logical AND |
| || | Logical OR |

! (NOT) evaluates a single expression and returns the opposite Boolean value. For example, (! a < b) returns NO if a is less than b and YES if a is greater than or equal to b.

&& (logical AND) evaluates two expressions and returns YES when both expressions result in YES. For example, (a < b) && (a < c) returns YES when a is less than both b and c. Otherwise, it returns NO.

|| (logical OR) evaluates two expressions and returns YES when either one or both expressions result in YES. For example, (a < b) && (a < c) returns YES when X is less than either b or c. It returns NO when a is greater than or equal to both b and c.

# Conditional operator

The conditional operator (?) evaluates an expression and enables you to do one thing if an expression is true and another if it is false:

```
condition ? result1 : result2;
```

If condition is true, the expression will execute result1; if it is not true, the expression will execute result2.

For example:

```
int a = 5;
int b = 6;

(a == b) ? NSLog(@"a is equal to b") :
NSLog(@"a is not equal to b") ;

(a != b) ? NSLog(@"a is equal to b") :
NSLog(@"a is equal to b");
```

If you were to build this code, you would find

```
a is not equal to b
a is NOT equal to b
```

Looks familiar, doesn't it?