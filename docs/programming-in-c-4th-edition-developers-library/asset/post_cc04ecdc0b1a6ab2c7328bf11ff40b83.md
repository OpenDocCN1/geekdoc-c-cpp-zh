
from the strings are compared.

```
char *strncpy (s1, s2, n)
```

Copies s2 to s1 until either the null character is reached or n characters have been copied, whichever occurs first. Returns s1.

```
char *strrchr (s, c)
```

Searches the string s for the last occurrence of the character c. If found, a pointer to the character in s is returned; otherwise, the null pointer is returned.

```
char *strpbrk (s1, s2)
```

Locates the first occurrence of any character from s2 inside s1, returning a pointer to it or the null pointer if not found.

```
size_t strspn (s1, s2)
```

Counts the maximum number of initial characters in s1 that consist only of characters from s2, returning the result.

```
char *strstr (s1, s2)
```

Searches the string s1 for the first occurrence of the string s2. If found, a pointer to the start of where s2 is located inside s1 is returned; otherwise, if s2 is not located inside s1, the null pointer is returned.

```
char *strtok (s1, s2)
```

Breaks the string s1 into tokens based on delimiter characters in s2. For the first call, s1 is the string being parsed and s2 contains a list of characters that delimit the tokens. The function places a null character in s1 to mark the end of each token as it is found and returns a pointer to the start of the token. On subsequent calls, s1 should be a null pointer. When no more tokens remain, a null pointer is returned.

```
size_t strxfrm (s1, s2, n)
```

Transforms up to n characters from the string s2, placing the result in s1. Two such transformed strings from the current locale can then be compared with strcmp.

## Memory Functions

The following routines deal with arrays of characters. They are designed for efficient searching of memory and for copying data from one area of memory to another. They require the header file <string.h>:

```
#include <string.h>
```

In the description of these routines, m1 and m2 are of type `void *`, c is an int that gets converted by the routine to an `unsigned char`, and n is an integer of type `size_t`.

```
void *memchr (m1, c, n)
```

Searches m1 for the first occurrence of c, returning a pointer to it if found, or the null pointer, if not found after examining n characters.

```
void *memcmp (m1, m2, n)
```

Compares the corresponding first n characters from m1 and m2. Zero is returned if both arrays are identical in their first n characters. If they're not, the difference between the corresponding characters from m1 and m2 that caused the first mismatch is returned. So, if the disagreeing character from m1 was less than the corresponding character from m2, a value less than zero is returned; otherwise, a value greater than zero is returned.

```
void *memcpy (m1, m2, n)
```

Copies n characters from m2 to m1, returning m1.

```
void *memmove (m1, m2, n)
```

Is like memcpy, but is guaranteed to work even if m1 and m2 overlap in memory.

```
void *memset (m1, c, n)
```

Sets the first n characters of m1 to the value c. memset returns m1.

Note that these routines attach no special significance to null characters inside the arrays. They can be used with arrays other than character arrays provided you cast the pointers accordingly to `void *`. So, if `data1` and `data2` are each an array of 100 ints, the call

Click here to view code image

```
memcpy ((void *) data2, (void *) data1, sizeof (data1));
```

copies all 100 integers from data1 to data2.

## Character Functions

The following functions deal with single characters. To use them, you must include the file `<ctype.h>` in your program:

```
#include <ctype.h>
```

Each of the functions that follow takes an int (c) as an argument and returns a TRUE value (nonzero), if the test is satisfied, and a FALSE (zero) value otherwise.

| Name | Test |
|---|---|
| isalnum | Is c an alphanumeric character? |
| isalpha | Is c an alphabetic character? |
| isblank | Is c a blank character (space or horizontal tab)? |
| iscntrl | Is c a control character? |
| isdigit | Is c a digit character? |
| isgraph | Is c a graphics character (any printable character except a space)? |
| islower | Is c a lowercase letter? |
| isprint | Is c a printable character (including a space)? |
| ispunct | Is c a punctuation character (any character except a space or alphanumeric)? |
| isspace | Is c a whitespace character (space, newline, carriage return, horizontal or vertical tab, or formfeed)? |
| isupper | Is c an uppercase letter? |
| isxdigit | Is c a hexadecimal digit character? |

The following two functions are provided for performing character translation:

```
int tolower(c)
```

Returns the lowercase equivalent of c. If c is not an uppercase letter, c itself is returned.

```
int toupper(c)
```

Returns the uppercase equivalent of c. If c is not a lowercase letter, c itself is returned.

## I/O Functions

The following describes some of the more commonly used I/O functions from the C library. You should include the header file <stdio.h> at the front of any program that uses one of these functions, using the following statement:

```
#include <stdio.h>
```

Included in this file are declarations for the I/O functions and definitions for the names EOF, NULL, stdin, stdout, stderr (all constant values), and FILE.

In the descriptions that follow, fileName, fileName1, fileName2, accessMode, and format are pointers to null-terminated strings, buffer is a pointer to a character array, filePtr is of type "pointer to FILE," n and size are positive integer values of type size_t, and i and c are of type int.

```
void clearerr (filePtr)
```

Clears the end of file and error indicators associated with the file identified by filePtr.

```
int fclose (filePtr)
```

Closes the file identified by filePtr and returns zero if the close is successful, or returns EOF if an error occurs.

```
int feof (filePtr)
```

Returns nonzero if the identified file has reached the end of the file and returns zero otherwise.

```
int ferror (filePtr)
```

Checks for an error condition on the indicated file and returns zero if an error exists, and returns nonzero otherwise.

```
int fflush (filePtr)
```

Flushes (writes) any data from internal buffers to the indicated file, returning zero on success and the value EOF if an error occurs.

```
int fgetc (filePtr)
```

Returns the next character from the file identified by filePtr, or the value EOF if an end-of-file condition occurs. (Remember that this function returns an int.)

```
int fgetpos (filePtr, fpos)
```

Gets the current file position for the file associated with filePtr, storing it into the fpos_t (defined in <stdio.h>) variable pointed to by fpos. fgetpos returns zero on success, and returns nonzero on failure. See also the fsetpos function.

Click here to view code image

```
char *fgets (buffer, i, filePtr)
```

Reads characters from the indicated file, until either i - 1 characters are read or a newline character is read, whichever occurs first. Characters that are read are stored into the character array pointed to by buffer. If a newline character is read, it will be stored in the array. If an end of file is reached or an error occurs, the value NULL is returned; otherwise, buffer is returned.

Click here to view code image

```
FILE *fopen (fileName, accessMode)
```

Opens the specified file with the indicated access mode. Valid modes are "r" for reading, "w" for writing, "a" for appending to the end of an existing file, "r+" for read/write access starting at the beginning of an existing file, "w+" for read/write access (and the previous contents of the file, if it exists, are lost), and "a+" for read/write access with all writes going to the end of the file. If the file to be opened does not exist, it is created if the accessMode is write ("w", "w+") or append ("a", "a+"). If a file is opened in append mode ("a" or "a+"), it is not possible to overwrite existing data in the file.

On systems that distinguish binary from text files, the letter b must be appended to the access mode (as in "rb") to open a binary file.

If the fopen call is successful, a FILE pointer is returned to be used to identify the file in subsequent I/O operations; otherwise, a null pointer is returned.

Click here to view code image

```
int fprintf (filePtr, format, arg1, arg2, ..., argn)
```

Writes the specified arguments to the file identified by filePtr, according to the format specified by the character string format. Format characters are the same as for the printf function (see Chapter 15, "Input and Output Operations in C"). The number of characters written is returned. A negative return value indicates that an error occurred on output.

```
int fputc (c, filePtr)
```

Writes the value of c (converted to an unsigned char) to the file identified by filePtr, returning c if the write is successful, and the value EOF otherwise.

```
int fputs (buffer, filePtr)
```

Writes the characters in the array pointed to by buffer to the indicated file until the terminating null character in buffer is reached. A newline character is not automatically written to the file by this function. On failure, the value EOF is returned.

Click here to view code image

```
size_t fread (buffer, size, n, filePtr)
```

Reads n items of data from the identified file into buffer. Each item of data is size bytes in length. For example, the call

Click here to view code image

```
numread = fread (text, sizeof (char), 80, in_file);
```

reads 80 characters from the file identified by in_file and stores them into the array pointed to by text. The function returns the number of data
