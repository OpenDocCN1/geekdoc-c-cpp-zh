```
int x = i+2;
++x;
// ...
}
else {
++x; // error : x is not in scope
}
++x; // error : x is not in scope
}
```

A branch of an if-statement cannot be just a declaration. If we need to introduce a name in a branch, it must be enclosed in a block (§9.2). For example:

# 230 Statements

# Chapter

9

```
void f1(int i)
{
if (i)
int x = i+2;
// error : declaration of if-statement branch
}
```