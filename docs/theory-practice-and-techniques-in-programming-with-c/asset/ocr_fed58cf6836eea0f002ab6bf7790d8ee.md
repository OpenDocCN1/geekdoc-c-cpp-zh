This could be read as: “baz equal to value pointed to by foo”, and the statement would actually assign the value 25 to baz, since foo is 1776, and the value pointed to by 1776 (following the example above) would be 25.

![](bbox=[0.2, 0.2, 0.8, 0.35])

It is important to clearly differentiate that foo refers to the value 1776, while *foo (with an asterisk * preceding the identifier) refers to the value stored at address 1776, which in this case is 25. Notice the difference of including or not including the dereference operator :

```
baz = foo; // baz equal to foo (1776)

baz = *foo; // baz equal to value pointed to by foo (25)
```

The reference and dereference operators are thus complementary:

+   - & is the address-of operator, and can be read simply as “address of”
+   - * is the dereference operator, and can be read as “value pointed to by”

Thus, they have sort of opposite meanings: An address obtained with & can be dereferenced with *.

Earlier, we performed the following two assignment operations:

```
myvar = 25;
foo = &myvar;
```

Right after these two statements, all of the following expressions would give true as result:

```
myvar == 25
&myvar == 1776
foo == 1776
*foo == 25
```