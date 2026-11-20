Notice how the two-dimensional character array has been initialized. The first subscript gives the number of names in the array, while the second subscript gives the length of each item in the array.

Instead of initializing names, had these names been supplied from the keyboard, the program segment would have looked like this...

```
for ( i = 0 ; i <= 5 ; i++ )
    scanf ( "%s", &masterlist[i][ 0 ] ) ;
```

While comparing the strings using strcmp( ), the addresses of the strings are being passed to it. If the two strings match, strcmp( ) would return a value 0, otherwise it would return a non-zero value.

The names would be stored in the memory as shown in Figure 16.1. Note that each string ends with a '\0'. The arrangement, as you can appreciate, is similar to that of a 2-D numeric array.

![](bbox=[0.17, 0.45, 0.85, 0.64])

Figure 16.1

Here, 65454, 65474, etc., are the base addresses of successive names. As seen in Figure 16.1 some of the names do not occupy all the bytes reserved for them. For example, even though 20 bytes are reserved for storing the name "akshay", it occupies only 7 bytes. Thus, 13 bytes go to waste. Similarly, for each name, there is some amount of wastage. This can be avoided using an 'array of pointers to strings'.

# Array of Pointers to Strings

As we know, a pointer variable always contains an address. Therefore, if we construct an array of pointers, it would contain a number of addresses. Following code snippet shows how names can be stored using an array of pointers.