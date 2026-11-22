an argument. The R call sort(x), for instance, does NOT change x. What about C?

Technically, C doesn't allow direct changes to arguments either. But the key is that C allows—and makes heavy use of—pointer variables. For example, consider the code:

```
int u;
int *v = &u;
*v = 8;
```

The ampersand in &u means that the expression evaluates to the memory address of u. The asterisk in v tells the compiler that we intend v to contain a memory address. Finally, the line

```
*v = 8;
```

says, “Put 8 in whatever memory location v points to.” This means that u will now contain 8!

Now we can see what is happening in that scanf() call. Let’s rewrite it this way:

```
int *z = &y[i];
scanf("%d", z);
```

We are telling the compiler to produce machine code that will place the value read from the keyboard to whatever memory location is pointed to by z—i.e., to place the value in y[i]. Convoluted, but this is how things work. We don’t need it in line 29, as we are not changing y[i].

The same principles are at work in lines 12 and 17. In the former, we state that x is a pointer variable. But how does that jibe with line 27? Why doesn’t the latter write something like &y? The reason is that array variables are considered pointers. The simple expression y (without a subscript) actually means &y[0].

If you are having trouble with this, console yourself with the fact that pointers are by far the most difficult concept that beguile novice C programmers (especially computer science students!). Just persist—you’ll quickly get used to it.