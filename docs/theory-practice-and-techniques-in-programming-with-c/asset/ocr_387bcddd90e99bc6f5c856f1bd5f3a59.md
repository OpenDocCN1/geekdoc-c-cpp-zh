We can also increment and decrement a pointer by using the ++ and − operators

In the expression \*p++, the increment operator applies to the pointer, and not to the value to which it points. It means: take the value \*p, then increment p, (not the dereferenced value \*p).

| The statement | Is the same as |
| --- | --- |
| x = | { |
| \*p++; | x = \*p; |
|  | p++; |
|  | } |

Relational operators , <=, >= can be applied to pointers that point to elements of the same array. For example:

```
...
char s[20], \*p1, \*p2;
p1 = &s[0];
p2 = &s[19];
while (p1 < p2) {
...
p1++;
}
```

All of the above allows us to scan through an array using a pointer variable rather than subscripts. Instead of

```
for (i = 0; i < 100; i++)
cout << a[i] << ' ';
```

we can write:

```
p = a;
for (i = 0; i < 100; i++) {
cout << \*p << ' ';
p++;
}
```