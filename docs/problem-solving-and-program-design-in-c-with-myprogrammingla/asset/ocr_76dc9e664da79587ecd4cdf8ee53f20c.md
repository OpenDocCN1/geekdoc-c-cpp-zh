# LIBRARY FACILITIES ALPHABETIZED BY NAME (continued)

| Syntax | Header File | Purpose |
|---|---|---|
| `void *calloc(size_t nitems, size_t size);` | stdlib.h | Allocates a memory block of size `nitems` x `size`, clears the block to zeros, and returns a pointer to the newly allocated block. |
| `double ceil(double x);` | math.h | Returns the smallest integer not less than x. |
| `void clearerr(FILE *stream);` | stdio.h | Resets `stream`'s error and end-of-file indicators to 0. |
| `clock_t clock(void);` | time.h | Returns processor time elapsed since the beginning of program invocation. |
| `double cos(double x);` | math.h | Calculates the cosine of a value (angle in radians). |
| `double cosh(double x);` | math.h | Calculates the hyperbolic cosine of a value. |
| `char *ctime(const time_t *time);` | time.h | Converts date and time value pointed to by `time` (the value returned by function `time`) into a 26-character string representing local time. |
| `double difftime(time_t time2, time_t time1);` | time.h | Calculates the difference between two times in seconds. |
| `div_t div(int numer, int denom);` | stdlib.h | Divides two integers, returning quotient and remainder in a structure whose components are `quot` and `rem`. |
| `void exit(int status);` | stdlib.h | Terminates program. Before termination, all files are closed, buffered output (waiting to be output) is written, and any registered "exit functions" (posted with `atexit`) are called; status of 0 indicates normal exit, a nonzero status indicates some error. |
| `double exp(double x);` | math.h | Calculates the exponential function e^x. |
| `double fabs(double x);` | math.h | Calculates the absolute value of a floating-point number. |
| `int fclose(FILE *stream);` | stdio.h | Closes the named stream. |
| `int feof(FILE *stream);` | stdio.h | Predicate that detects end of file on a stream. |
| `int ferror(FILE *stream);` | stdio.h | Predicate that detects errors on a stream. |
| `int fflush(FILE *stream);` | stdio.h | Flushes a stream: if the stream has buffered output, `fflush` writes the output for `stream` to the associated file. |
| `int fgetc(FILE *stream);` | stdio.h | Gets a character from a stream. |
| `int fgetpos(FILE *stream, fpos_t *pos);` | stdio.h | Gets the current file pointer and stores it in the location pointed to by `pos`. |

*clock_t is used to represent processor time.
*time_t is used to represent calendar time.