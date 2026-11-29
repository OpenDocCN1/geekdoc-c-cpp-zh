# **C90**

This requirement is not specified in the C90 Standard.
Structures declared using different tags are now considered to be different types.

```
```c
1  #include <stdio.h>                xfile.c
2
3  extern int WG14_N685(struct tag1 *, struct tag1 *);
4
5  struct tag1 {
6      int m1;
7      m2;
8  } st1;
9
10 void f(void)
11 {
12     if (WG14_N685(&st1, &st1))
13     {
14         printf("optimized\n");
15     }
16     else
17     {
18         printf("unoptimized\n");
19     }
20 }
```
```

```
```c
1  struct tag2 {                    yfile.c
2      int m1;
3      m2;
4  };
5  struct tag3 {
6      int m1,
7      m2;
8  };
9
10 int WG14_N685(struct tag2 *pst1,
11                    struct tag3 *pst2)
12 {
13     pst1->m1 = 2;
14     pst2->m1 = 0;     /* as alias? */
15
16     return pst1->m1;
17 }
```
```

An optimizing translator might produce **optimized** as the output of the program, while the same translator with optimization turned off might produce **unoptimized** as the output. This is because translation unit yfile.c defines func with two parameters each as pointers to different structures, and translation unit xfile.c calls WG14_N685func but passes the address of the same structure for each argument.

# Other Languages

Very few other languages make use of the concept of tags.

# Coding Guidelines

While the spelling of tag names might be thought not to alter the behavior of a program, the preceding example shows how a translator might rely on the information provided by *tag* names to make optimization decisions. While translators that take such information into account are rare, at the time of this writing, the commercial pressure to increase the quality of generated machine code means that such translators are likely