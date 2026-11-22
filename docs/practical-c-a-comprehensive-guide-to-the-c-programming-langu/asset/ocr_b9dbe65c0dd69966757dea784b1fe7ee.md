This program opens a file, reads lines of text from it, and prints them to the console.

# 8. Bit Manipulation:

C:

```
#include <stdio.h>

int countBits(int n) {
    int count = 0;
    while (n) {
        count += n & 1;
        n >>= 1;
    }
    return count;
}

int main() {
    printf("Number of 1 bits in 5: %d\n", countBits(5));
    printf("Number of 1 bits in 7: %d\n", countBits(7));

    return 0;
}
```

This program defines a function that takes an integer as an argument and returns the number of bits that are set to 1 in the binary representation of the integer.

# 9. Error Handling:

C:

```
#include <stdio.h>

int main() {
    FILE *file = fopen("test.txt", "r");
    if (file == NULL) {
```