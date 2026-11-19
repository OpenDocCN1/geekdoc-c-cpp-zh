If we need to manipulate a pointer to a string, we should never manipulate the value of the original pointer. Instead, we declare another pointer variable, i.e., b, and afterwards we assign the pointer value in the variable a to the variable b, as shown below.

```
char* b;
b = a;
```

Now, the value of the pointer in variable b can be modified without losing track of the pointer to the beginning of the string, which continues to be stored in variable a. as shown in Figure 6.1.

# Advancing Into a Character Array Which Holds a null-terminated Character String

```
char X [24] = "Mary had a little lamb.";
char *Y;
Y = X; // Assign value of constant X to pointer variable Y
++Y; // Note: length of stride is one character

Y now contains the address of the next character of the array

M a r y   h a d   a   l i t t l e   l a m b . \0

X points to start of character array
```

# Figure 6.1

When the pointer variable b is declared, there is no string associated with it. However, the variable b is expected to behave as a pointer to a string. So the compiler produces a