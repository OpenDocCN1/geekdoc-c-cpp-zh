In this way there is no need to add null character to the last.

```
Program-
main() {
char s[10];
int i;
printf("Enter your name");
gets(s);
puts(&s[0]);
}
```

# String Related Functions-

+   - strlen( )
+   - strrev( )
+   - strlwr( )
+   - strupr( )
+   - strcpy( )
+   - strcmp( )
+   - strcat( )

# Handling Multiple Strings-

```
char s[3][10]={"BHOPAL","DELHI","KANPUR"};
```

![](bbox=[0.316, 0.644, 0.722, 0.773])

Two dimensional arrays will use to store multiple strings. Two dimensional arrays of char type have been created here. Let's write it in rows and columns. Physically, it is stored in the linear itself. We have to store as many strings. Will create the same array. If we have to input the array from the user then how will we understand it from the program. If we have to input the array from the user then how will we understand it