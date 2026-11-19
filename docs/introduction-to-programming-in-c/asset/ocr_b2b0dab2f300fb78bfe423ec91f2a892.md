construed to contain a character string composed of the letters a, b, and c and the null-terminator.

```
char c[4] = {'a', 'b', 'c', '\0'};
```

The array c could have also been initialized using a quoted string as shown below, which would cause the C++ compiler to produce exactly the same effect.

```
char c[4] = "abc";
```

Also, when the value string is provided, the size of the character array does not have to be provided because it is implied by the length of the string. Thus, the following declaration will declare the character array c to have four elements and to contain the same character values as the two previous declarations of the array.

```
char c[] = "abc";
```

Observe that the name c specifies the address of the initial location of the character array known as c. As such, it has a fixed place in its program's run-unit. In other words, the name c represents a constant address in its program's address space, and it is a special type of symbolic constant which is known as an address constant. As an address constant, it can be assigned to an address variable. For example, if the variable e is defined as a pointer to char, then the address constant c can be assigned to it.

```
char* e;
e = c;
```

However, nothing can be assigned to the address constant c. If you attempt to make such an assignment in a program, the compiler will give you an error message that says Invalid lvalue assign. If you encounter this message in one of your first few programs, it