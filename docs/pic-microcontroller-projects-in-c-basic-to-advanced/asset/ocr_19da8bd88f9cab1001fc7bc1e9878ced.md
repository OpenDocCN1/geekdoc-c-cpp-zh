Strings are character arrays with a null terminator. Strings can either be declared by enclosing the string in double quotes, or each character of the array can be specified within single quotes, and then terminated with a null character:

```
unsigned char Mystring[] = "COMP";
```

And

```
unsigned char Mystring[] = {'C', 'O', 'M', 'P', '\0'};
```

In C programming language, we can also declare arrays with multiple dimensions. In the following example, a two-dimensional array named P is created having three rows and four columns. Altogether, the array has 12 elements. The first element of the array is P[0][0], and the last element is P[2][3]. The structure of this array is shown below:

| P[0][0] | P[0][1] | P[0][2] | P[0][3] |
|---|---|---|---|
| P[1][0] | P[1][1] | P[1][2] | P[1][3] |
| P[2][0] | P[2][1] | P[2][2] | P[2][3] |

# 2.3 Pointers

Pointers are an important part of the C language and they hold the memory addresses of variables. Pointers are declared same as any other variables, but with the character ("*") in front of the variable name. In general, pointers can be created to point to (or hold the addresses of) character variables, integer variables, long variables, floating point variables, or functions.

In the following example, an unsigned character pointer named pnt is declared:

```
unsigned char *pnt;
```

When a new pointer is created, its content is initially unspecified and it does not hold the address of any variable. We can assign the address of a variable to a pointer using the ("&") character:

```
pnt = &Count;
```

Now pnt holds the address of variable Count. Variable Count can be set to a value by using the character ("*") in front of its pointer. For example, Count can be set to 10 using its pointer:

```
*pnt = 10; //Count = 10
```

Which is same as

```
Count = 10; //Count = 10
```