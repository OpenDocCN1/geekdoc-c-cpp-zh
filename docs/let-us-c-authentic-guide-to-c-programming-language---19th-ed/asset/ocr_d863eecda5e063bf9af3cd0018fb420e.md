# Question 38

What's the difference between a null pointer, a NULL macro, the ASCII NULL character and a null string?

# Answer

A null pointer is a pointer, which doesn't point anywhere.

A NULL macro is used to represent the null pointer in source code. It has a value 0 associated with it.

The ASCII NULL character has all its bits as 0 but doesn't have any relationship with the null pointer.

The null string is just another name for an empty string "".

# Question 39

Is there any difference in the following two statements?

```
char *ch = "Nagpur" ;
char ch[] = "Nagpur" ;
```

# Answer

Yes. In the first statement, the character pointer ch stores the address of the string 'Nagpur'. The pointer ch can be made to point to some other character string (or even nowhere). The second statement, on the other hand, specifies that space for 7 characters be allocated and that the name of the location is ch. Thus, it specifies the size as well as initial values of the characters in array ch.

# Question 40

When are char a[] and char *a treated as same by the compiler?

# Answer

When using them as formal parameters while defining a function.

# Question 41

What is the difference in the following declarations?

```
char *p = "Samuel" ;
char a[] = "Samuel" ;
```