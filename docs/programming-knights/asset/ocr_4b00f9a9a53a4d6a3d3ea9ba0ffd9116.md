```
```c
for (j=i+1; j<SIZE; j++) {
    if (equal(my_set[i],my_set[j]))
        printf("Blocks %d and %d are identical.\n",i,j);
    }
}
```
```

```
```c
// Post-condition: b will be initialized
// with information entered by the user.
void setup_block(struct block *b) {
    printf("Enter number, letter & color\n");
    scanf("%d %c %c", &b->number,
    &b->letter), &b->color));
}
```
```

```
```c
// Post-condition: b's components will be
// printed out.
void print_block(struct block b) {
    printf("%d %c %s\n, b.number, b.letter,
    b.color);
}
```
```

```
```c
// Post-condition: Will return 1 if each
// corresponding component of blocks a and b
// are equal, 0 otherwise.
int equal(struct block a, struct block b) {
    if (a.number == b.number && a.letter == b.letter &&
    !strcmp(a.color, b.color))
    return 1;
    else
    return 0;
}
```
```