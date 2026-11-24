```
```c
printf("Which choice would you like?\n");
printf("1. Print a normal right triangle, left justified.\n");
printf("2. Print a right triangle, backwards.\n");
printf("3. Print a pyramid.\n");
printf("4. Print a parallelogram.\n");
printf("5. Quit.\n");
```
```

```
```c
// Loop until a valid answer is entered.
while (1) {
    scanf(" %d", &choice);

    if (choice < TRI || choice > QUIT)
        printf("Sorry, that is not a valid choice, try again.\n");
    else
        break;
}

return choice;
}
```
```

```
```c
// Pre-conditions: c is a printable character and n >= 0.
// Post-conditions: c will be printed n times.
void printChars(char c, int n) {
    int i;

    for (i=0; i<n; i++)
        printf("%c", c);
}
```
```

```
```c
// Pre-conditions: c is a printable character and n >= 0.
// Post-conditions: A triangle design will be printed
// with the character c on n rows.
void printTriangle(char c, int n) {
    int i;

    for (i=1; i<=n; i++) {
        printChars(c, i);
        printf("\n");
    }
}
```
```

```
```c
// Pre-conditions: c is a printable character and n >= 0.
// Post-conditions: A backward triangle design will be
// printed with the character c on n rows.
void printBackwardTriangle(char c, int n) {
    int i;
    for (i=n; i>0; i--) {
        printChars(c, i);
```
```