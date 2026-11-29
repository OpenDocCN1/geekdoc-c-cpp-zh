# 6.2.4 Storage durations of objects

```
1 extern int n;
2 extern char gc;
3 extern char *pc = &gc;
4
5 void f(void)
6 {
7 block_start;;
8 /*
9 * At this point the lifetime of ca has not yet started. Jumping back to
10 * this point, from a point where the lifetime has started, will terminate
11 * the lifetime.
12 */
13 n*++;
14 /*
15 * First time around the loop pc points at storage allocated for gc.
16 * On second and subsequent iterations pc will have been pointing at an
17 * object whose lifetime has terminated (giving it an indeterminate value).
18 */
19 pc[0] = 'z';
20
21 char ca[n]; /* Lifetime of ca starts here. */
22 pc=ca;
23
24 if (n < 11)
25 goto block_start;
26 }
```



If the scope is entered recursively, a new instance of the object is created each time.

# Commentary

A scope can only be entered recursively through a recursive function call. This behavior is the same as for objects that don't have a VLA type. Functions containing VLAs are reentrant, just like functions containing any other object type.

The functions in the standard library are not guaranteed to be reentrant.

# Other Languages

This behavior is common to all block scoped languages.

# Common Implementations

In practice few function definitions are used in a way that requires their implementation to be reentrant. Some implementations\[1370\] assume that functions need not be reentrant unless explicitly specified as such (e.g., by using a keyword such as **reentrant**).



The initial value of the object is indeterminate.

# Commentary

Objects having a VLA type are no different from objects having any other type.

# Common Implementations

The usage patterns of objects having a VLA type are not known. Whether they are less likely to have their values from a previous lifetime in a later lifetime than objects having other types is not known.