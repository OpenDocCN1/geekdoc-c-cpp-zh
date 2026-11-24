# 10. What will the output of the following code segment be?

```
main()
{
   int a=10,b=20;
   printf("%d %d\n",a,b);
   a=a/b;
   b=a/b;
   a=a/b;
   printf("%d %d\n",a,b);
   a=a*b;
   b=a/b;
   a=a/b;
   printf("%d %d\n",a,b);
   a=a^b;
   b=a^b;
   a=a^b;
   printf("%d %d\n",a,b);
}
```

The code provides three different ways to swap the contents of two variables without using a temporary variable.

+   Initially, a=10, b=20. On execution of statements:
+   a=a/b; //a will become 20
+   b=a/b; //b will become 10
+   a=a/b; //a will become 20
+   Values are swapped.
+   a=a/b; //a will become 30
+   b=a/b; //b will become 20
+   a=a/b; //a will become 10
+   Values are swapped again.
+   a=a/b; //a will become 30
+   b=a/b; //b will become 10
+   a=a/b; //a will become 20
+   Values are swapped again.

```
Hence, the output of the code would be:
10 20
20 10
20 20
20 10
```

# Code Snippets

Determine the output of the following code snippets. Assume that the inclusion of the required header files has been made and there is no prototyping error due to them.

```
11. main()
{
   int a;
   a=2^3*4%5-3/2&6;
   printf("%d",a);
}
```