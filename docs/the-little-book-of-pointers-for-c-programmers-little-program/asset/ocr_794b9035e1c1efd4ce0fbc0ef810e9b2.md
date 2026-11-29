# Visualizing Pointers and Arrays

To help clarify the relationship between an array, an address and a pointer, look at this diagram:

| Name | str1 |  |  |  |  |  |
|---|---|---|---|---|---|---|
| Data | 'H' | 'e' | 'l' | 'l' | 'o' | '\0' |
| Address | 7339688 |  |  |  |  |  |

| Data | 'G' | 'o' | 'o' | 'd' | 'b' | 'y' | 'e' | '\0' |
|---|---|---|---|---|---|---|---|---|
| Address | 13794104 |  |  |  |  |  |  |  |

| Name | str2 |
|---|---|
| Data | 13794104 |
| Address | 7339676 |

![](bbox=[0.22, 0.34, 0.3, 0.43])

The diagram shows an array of char, str1, and a pointer to char, str2. I might create those using this code:

```
```c
char str1[] = "Hello";
char *str2 = "Goodbye";
```
```

str1 is the address of the character array "Hello" and it is also the address of the first char 'H' in that array: 7339688.

str2 (the pointer) has its own address (7339676) but its value – the data that the pointer 'contains' – is a different address (13794104) which is the address of the char array "Goodbye" and also of the first character 'g' in that array.

In this example, the array "Goodbye" does not have a name. It simply exists as some characters stored at an address. The only way to get at those characters is by using the pointer, str2, to find the location of the array of characters.