And this is the output:

```
```
Hello world H 17825380 17825380 17825380
```
```

This displays the string "Hello world" which is the array of characters assigned to the identifier str1. Then it shows the character at index 0, str1[0], which here is the 'H' of "Hello world". Then it prints the address of the array, &str1, which is this number (here 17825380) representing the memory location of the character array str1. Then it prints the address of the first character in the character array, &str1[0], which is the same (17825380) as the address of the array itself. And finally it prints str1 as an integer (using %d) instead of as a string (using %s) and once again the address of the array is shown (17825380).

# ## %s or %d

Why does %d display the address of the string but %s displays the string itself? When displaying a string using a numeric format specifier such as %d or %p, the printf() function displays the address of the start of the array. But when displaying a string using the string format specifier %s it reads and shows all the characters starting at the address of the string identifier (the first character in the array of characters) up until the first null character which terminates the string.

Let me repeat what I said at the beginning of this chapter, because it is important that you understand this:

+   - The address of an array is the same as the address of the first item in the array.
+   - The name of the array – that is the name you give to the array identifier – is also the address of the array.

In other words, while we may tend to think of arrays as fixed-length lists, in fact, an array is really an address. It is the address at which the first element in a list of data elements is stored.

When we iterate over the elements in an array, we are really moving to new addresses at offsets from the start of the array. An offset is a certain number of bytes (the number of bytes depends on the size of each data element) away from the starting address of the array.

In other programming languages, you may not need to understand the nitty-gritty details of arrays and addresses. In C, you do. Often when you are dealing with arrays you