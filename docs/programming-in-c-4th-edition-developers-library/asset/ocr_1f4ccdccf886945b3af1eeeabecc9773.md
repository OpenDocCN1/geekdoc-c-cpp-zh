were used instead. As another example, if i is equal to 1, then the statement

```
x = a[--i];
```

has the effect of assigning the value of a[0] to x because the variable i is decremented before its value is used to index into a. The statement

```
x = a[i--];
```

used instead has the effect of assigning the value of a[1] to x because i is decremented after its value has been used to index into a.

As a third example of the distinction between the pre- and post- increment and decrement operators, the function call

```
printf ("%i\n", ++i);
```

increments i and then sends its value to the printf () function, whereas the call

```
printf ("%i\n", i++);
```

increments i after its value has been sent to the function. So, if i is equal to 100, the first printf () call displays 101, whereas the second printf () call displays 100. In either case, the value of i is equal to 101 after the statement has executed.

As a final example on this topic before presenting [Program 10.14](), if textPtr is a character pointer, the expression

```
*(++textPtr)
```

first increments textPtr and then fetches the character it points to, whereas the expression

```
*(textPtr++)
```

fetches the character pointed to by textPtr before its value is incremented. In either case, the parentheses are not required because the * and ++ operators have equal precedence but associate from right to left.

Now go back to the copyString () function from [Program 10.13]() and rewrite it to incorporate the increment operations directly into the assignment statement.

Because the to and from pointers are incremented each time after the assignment statement inside the for loop is executed, they should be incorporated into the assignment statement as post-increment operations. The revised for loop of Program 10.13 then becomes

```
for ( ; *from != '\0'; )
*to++ = *from++;
```

Execution of the assignment statement inside the loop proceeds as follows. The