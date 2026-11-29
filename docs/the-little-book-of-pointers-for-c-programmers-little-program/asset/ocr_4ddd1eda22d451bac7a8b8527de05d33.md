# # A String Pointer is a Pointer to Char

In C, a string is an array of characters terminated by the null character '\0' so I can declare a string as a pointer to a char – that is, a pointer to the address of the start of the array of characters in a string.

When I initialize a string or, as here, a string element in an array, C automatically appends a null character to that string:

```
```
words[0] = "zero";
```
```

In this example, the string at index 0 of the words array contains these characters: 'z', 'e', 'r', 'o', '\0'.

So we now have an array named words containing three elements. Each element is itself an array of chars (the strings "zero", "one", "two"):

| | | | | | |
|---|---|---|---|---|---|
| words[0] | 'z' | 'e' | 'r' | 'o' | '\0' |
| words[1] | 'o' | 'n' | 'e' | '\0' | |
| words[2] | 't' | 'w' | 'o' | '\0' | |

This code assigns to my ppc variable, the address of the words array:

```
```
ppc = words;
```
```

In a for loop I iterate through the array of strings and in the while loop (which is inside the for loop), I iterate through the characters in each string:

```
```c
for (int i = 0; i < LENGTH; i++) {
    ppc = words + i;
    pc = *ppc;
    while (*pc != 0) {
        printf("%c ", *pc);
        pc += 1;
    }
    printf("\n");
}
```
```

The code in the while loop prints the characters one by one, with a space between each character. On the first turn through the for loop, this is displayed:

```
```
z e r o
```
```