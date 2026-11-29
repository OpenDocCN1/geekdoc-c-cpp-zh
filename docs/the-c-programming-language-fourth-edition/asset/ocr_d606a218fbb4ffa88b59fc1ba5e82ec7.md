```
left /= d;
break;
}
```

Here, **d** is declared and initialized and the value of **d** after initialization is tested as the value of the condition. The scope of **d** extends from its point of declaration to the end of the statement that the condition controls. For example, had there been an else-branch to the if-statement, **d** would be in scope on both branches.

# Section 9.4.3

# Declarations in Conditions

The obvious and traditional alternative is to declare **d** before the condition. However, this opens the scope (literally) for the use of **d** before its initialization or after its intended useful life: **double d;**

```
// ...
d2 = d;
// oops!
// ...
if (d = prim(true)) {
left /= d;
break;
}
// ...
```