references the member m of the structure y and is of the type declared for the member m

```
x.m = v
```

assigns v to the member m of x and is of the type declared for the member m

```
x = y
```

assigns y to x and is of type struct s

```
f (y)
```

calls the function f, passing contents of the structure y as the argument; inside f, the formal parameter must be declared to be of type struct s

```
return y;
```

returns the structure y; the return type declared for the function must be struct s

# 5.15 Basic Operations with Pointers

Given that

```
x
```

is an lvalue expression of type t

```
pt
```

is a modifiable lvalue expression of type “pointer to t”

```
v
```

is an expression

then the expression

```
&x
```

produces a pointer to x and has type “pointer to t”

```
pt = &x
```

sets pt pointing to x and has type “pointer to t”

```
pt = 0
```

assigns the null pointer to pt

```
pt == 0
```

tests to see if pt is null