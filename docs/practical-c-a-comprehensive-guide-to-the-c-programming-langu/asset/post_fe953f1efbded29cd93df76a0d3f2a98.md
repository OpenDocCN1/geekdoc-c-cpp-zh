
```c
return 0;
}
```

## Calculating the Length of a String: `strlen()`

The `strlen()` function calculates the length of a string.

- Input: A string whose length to calculate.
- Output: The length of the string (excluding the null-terminating character).

C:

```c
#include <stdio.h>
#include <string.h>

int main() {
    char str[] = "Hello, World!";
    size_t length = strlen(str);

    printf("Length of string is %zu\n", length);

    return 0;
}
```

## Copying Strings: `strcpy()`, `strncpy()`

The `strcpy()` function copies the contents of one string into another.

The `strncpy()` function copies up to n characters from the source string into the destination string.

- Input: Two strings - the destination string and the source string. For `strncpy()`, an additional size parameter is also required.
- Output: A pointer to the destination string.

C:

```c
#include <stdio.h>
#include <string.h>

int main() {
    char src[] = "Hello, World!";
    char dest[20];

    strcpy(dest, src);
    printf("Copied string: %s\n", dest);

    strncpy(dest, "Hello", 5);
    dest[5] = '\0'; // add null-terminating char
    printf("Copied string with strncpy: %s\n", dest);

    return 0;
}
```

## Concatenating Strings: `strcat()`, `strncat()`

The `strcat()` function appends the source string to the destination string.

The `strncat()` function appends up to n characters from the source string to the destination string.

- Input: Two strings - the destination string and the source string. For `strncat()`, an additional size parameter is also required.
- Output: A pointer to the destination string.

C:

```c
#include <stdio.h>
#include <string.h>

int main() {
    char dest[20] = "Hello";
    char src[] = ", World!";

    strcat(dest, src);
    printf("Concatenated string: %s\n", dest);

    strcpy(dest, "Hello"); // reset dest
    strncat(dest, src, 6); // append only 6 characters
    printf("Concatenated string with strncat: %s\n", dest);
}
```

## Comparing Strings: `strcmp()`, `strncmp()`

The `strcmp()` function compares two strings lexicographically.

The `strncmp()` function compares up to n characters from two strings.

- Input: Two strings to compare. For `strncmp()`, an additional size parameter is also required.
- Output: An integer less than, equal to, or greater than zero if the first string is found, respectively, to be less than, to match, or be greater than the second string.

C:

```c
#include <stdio.h>
#include <string.h>

int main() {
    char str1[] = "Hello";
    char str2[] = "World";
    int result;

    result = strcmp(str1, str2);
    if(result < 0) {
        printf("str1 is less than str2\n");
    } else if(result == 0) {
        printf("str1 is equal to str2\n");
    } else {
        printf("First four characters of str1 are greater than those of str2\n");
    }
    return 0;
}
```

## Memory Manipulation Functions: `memcpy()`, `memmove()`, `memset()`

The `memcpy()` function copies n bytes from the source memory area to the destination memory area, returning a pointer to the destination. It does not handle overlapping areas.

- Input: Two memory areas (destination and source), and a size_t n.
- Output: A pointer to the destination memory area.

The `memmove()` function also copies n bytes from source to destination, but it handles overlapping memory areas safely. It returns a pointer to the destination memory area.

- Input: Two memory areas (destination and source), and a size_t n.
- Output: A pointer to the destination memory area.

The `memset()` function fills the first n bytes of the memory area pointed to by s with the constant byte c, returning a pointer to the memory area.

- Input: A memory area, a constant byte, and a size_t n.
- Output: A pointer to the memory area.

C:

```c
#include <stdio.h>
#include <string.h>

int main() {
    char src[] = "Hello, world!";
    char dest1[20];
    char dest2[20];
    char dest3[20];

    memcpy(dest1, src, strlen(src) + 1);
    memmove(dest2, src, strlen(src) + 1);
    memset(dest3, '$', 5);

    printf("After memcpy: %s\n", dest1);
    printf("After memmove: %s\n", dest2);
    printf("After memset: %s\n", dest3);
    return 0;
}
```

By understanding how to use these functions, you can manipulate strings and memory areas effectively in your C programs. Remember to check and handle any errors that these functions may produce, to ensure the robustness of your programs.

With this understanding of string functions in C, you are equipped to perform a variety of operations on strings to meet your program's requirements.

## 2.18.4 INPUT/OUTPUT FUNCTIONS

The I/O functions can be utilized once the library (stdio.h) is included in your program.

### Opening and Closing Files: `fopen()`, `fclose()`

The `fopen()` function opens a file and returns a pointer to it. The `fclose()` function closes an opened file.

- Input: For `fopen()`, a filename and a mode. The mode can be "r" for reading, "w" for writing, "a" for appending, and more. For `fclose()`, a pointer to a file.
- Output: For `fopen()`, a pointer to the opened file. For `fclose()`, zero on success, EOF on error.

C:

```c
#include <stdio.h>

int main() {
    FILE* fp = fopen("test.txt", "r");
    if (fp == NULL) {
        printf("Failed to open file\n");
        return 1;
    }

    // file operations go here

    fclose(fp);
    return 0;
}
```

### Reading from and Writing to Files: `fread()`, `fwrite()`

The `fread()` function reads data from a file into a buffer. The `fwrite()` function writes data from a buffer to a file.

- Input: For both functions, a pointer to a buffer, a size of an element, a count of elements, and a pointer to a file.
- Output: For both functions, the count of elements successfully read or written.

C:

```c
#include <stdio.h>

int main() {
FILE* fp = fopen("test.bin", "wb");
int data[5] = {1, 2, 3, 4, 5};
fwrite(data, sizeof(int), 5, fp);
fclose(fp);

fp = fopen("test.bin", "rb");
int buffer[5];
fread(buffer, sizeof(int), 5, fp);
for (int i = 0; i < 5; i++) {
printf("%d ", buffer[i]);
}
fclose(fp);

return 0;
}
```

### Reading from and Writing to Files Character by Character: `fgetc()`, `fputc()`

The `fgetc()` function reads a character from a file. The `fputc()` function writes a character to a file.

- Input: For `fgetc()`, a pointer to a file. For `fputc()`, a character and a pointer to a file.
- Output: For `fgetc()`, the character read on success, EOF on end of file or error. For `fputc()`, the character written on success, EOF on error.

C:

```c
#include <stdio.h>

int main() {
FILE* fp = fopen("test.txt", "w");
fputc('A', fp);
fclose(fp);
}
```

```c
fp = fopen("test.txt", "r");
char ch = fgetc(fp);
printf("%c\n", ch);
fclose(fp);

return 0;
}
```

### Reading from and Writing to Files Line by Line: `fgets()`, `fputs()`

The `fgets()` function reads a line from a file. The `fputs()` function writes a line to a file.

- Input: For `fgets()`, a pointer to a buffer, a maximum count of characters to read, and a pointer to a file. For `fputs()`, a pointer to a string and a pointer to a file.
- Output: For `fgets()`, a pointer to the buffer on success, NULL on end of file or error. For `fputs()`, a nonnegative value on success, EOF on error.

C:

```c
#include <stdio.h>

int main() {
    FILE* fp = fopen("test.txt", "w");
    fputs("Hello, world!\n", fp);
    fclose(fp);

    fp = fopen("test.txt", "r");
    char buffer[256];
    fgets(buffer, sizeof(buffer), fp);
    printf("%s", buffer);
    fclose(fp);

    return 0;
}
```

### Formatted Input and Output: `fprintf()`, `fscanf()`
