![](bbox=[0.21, 0.1, 0.79, 0.35])

+   Every expression can be classified into *exactly one* of the three following categories:

+   1 lvalue
+   2 prvalue (pure rvalue)
+   3 xvalue (expiring value)

+   An expression that is an lvalue or xvalue is called a *glvalue* (generalized lvalue).

+   An expression that is a prvalue or an xvalue is called an *rvalue*.

+   Every expression is either an lvalue or an rvalue (but not both).

+   Whether or not it is safe to move (instead of copy) depends on whether an lvalue or rvalue is involved.