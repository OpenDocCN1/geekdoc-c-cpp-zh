
In this example, the `initialize_array()` function allocates memory for `array` and initializes its contents. A check is made to avoid initializing `array` if an actual `size` argument is too large. However, if `size` is negative, this check will pass, and `malloc()` will be passed a negative size. Because `malloc()` takes a `size_t` argument, size is converted to a very large unsigned number. When a signed integer type is converted to an unsigned integer type, the width (2^N) of the new type is repeatedly added or subtracted to bring the result into the representable range. Consequently, this conversion could result in a value larger than `MAX_ARRAY_SIZE`. This error can be eliminated by declaring `size` as `size_t` and not `int`.

### Truncation Errors

The following program contains a buffer overflow vulnerability that results from an integer truncation error:

```
Click here to view code image
1 int main(int argc, char *argv[]) {
2     unsigned short int total;
3     total = strlen(argv[1]) + strlen(argv[2]) + 1;
4     char *buff = (char *)malloc(total);
5     strcpy(buff, argv[1]);
6     strcat(buff, argv[2]);
7     /* ... */
8 }
```

The program accepts two string arguments and calculates their combined length (plus an extra byte for the terminating null character). The program allocates enough memory to store the concatenated strings. The first string argument is copied into the buffer, and the second argument is concatenated to the end of the first argument.

At first glance, you wouldn't expect a vulnerability to exist because the memory is dynamically allocated as required to contain the two strings. However, an attacker can supply arguments such that the sum of the lengths of these strings cannot be represented by the `unsigned short` integer total. As a result, the value reduced modulo the number that is 1 greater than the largest value that can be represented by the resulting type. For example, if the first string argument has a length of 65,500 characters and the second string argument has a length of 36 characters, the sum of the two lengths + 1 is 65,537. The `strlen()` function returns a result of the unsigned integer type `size_t`. Variables of type `size_t` are guaranteed to be of sufficient precision to represent the size of an object. For most implementations, the width of `size_t` is greater than the width of `unsigned short`, meaning a demon is required.

Assuming, for example, 16-bit short integers, the result of the assignment on line 3 is (65,500 + 37) % 65,536 = 1. The `malloc()` call successfully allocates the requested byte, and the `strcpy()` and `strcat()` invocations result in buffer overflow.

The following `char_arr_dup()` function also shows how a truncation error may lead to a vulnerability:

```
Click here to view code image
1 char *char_arr_dup(char *s, long size) {
2     unsigned short bufSize = size;
3     char *buf = (char *)malloc(bufSize);
4     if (buf) {
5         memcpy(buf, s, size);
6         return buf;
7     }
8     return NULL;
}
```

The `char_arr_dup()` function is similar to the POSIX `strdup()` function in that it allocates storage for a character array of sufficient size to make an exact copy of the character array referenced by `s`. The only difference is that the `char_arr_dup()` function accepts a character array and not a null-terminated byte string, so it is also necessary to provide an additional argument that specifies the length of the array.

The formal parameter `size` is declared `long` and used as an argument to `memcpy()`. The `size` parameter is also used to initialize `bufSize` on line 2, which in turn is used to allocate memory for `buf` on line 3.

At first glance, this function appears to be immune to a buffer overflow because the size of the destination buffer for `memcpy()` is dynamically allocated. But the problem is that `size` is temporarily stored in the `unsigned short` `bufSize`. For implementations in which `LONG_MAX > USHRT_MAX`, a truncation error will occur on line 2 for values of `size` greater than `USHRT_MAX`. This would be only an error, not a vulnerability, if `bufSize` were used for the calls to both `malloc()` and `memcpy()`. However, because `bufSize` is used to allocate the size of the buffer and `size` is used as the size on the call to `memcpy()`, a buffer overflow is possible.

Note that some compilers will diagnose the truncation on line 2 at higher warning levels.

### Nonexceptional Integer Logic Errors

Many exploitable software flaws do not require an exceptional condition to occur but are simply a result of poorly written code. The following function contains a security flaw caused by using a signed integer as an index variable:

```
Click here to view code image
01 int *table = NULL;
02 int insert_in_table(int pos, int value) {
03   if (!table) {
04     table = (int *)malloc(sizeof(int) * 100);
05   }
06   if (pos > 99) {
07     return -1;
08   }
09   table[pos] = value;
10   return 0;
11 }
```

The insert_in_table function inserts a value at position pos in an array of integers. Storage for the array is allocated on the heap on line 4 the first time the function is called. The range check on lines 6, 7, and 8 ensures that pos is not greater than 99. The value is inserted into the array at the specified position on line 9.

Although no exceptional condition can occur, a vulnerability results from the lack of range checking of pos. Because pos is declared as a signed integer, both positive and negative values can be passed to the function. An out-of-range positive value would be caught on line 6, but a negative value would not.

The following assignment statement from line 9:

```
table[pos] = value;
```

is equivalent to

```
(table + pos * sizeof(int)) = value;
```

If pos is negative, value will be written to location pos * sizeof(int) bytes before the start of the actual buffer. This is considered an arbitrary write condition and is a common source of vulnerabilities. This security flaw could be eliminated by declaring the formal argument pos as an unsigned integer type (such as size_t) or by checking both the upper and lower bounds as part of the range check.

## 5.6. Mitigation Strategies

Mitigations are methods, techniques, processes, tools, or runtime libraries that can prevent or limit exploits against vulnerabilities. At the source code level, a mitigation may involve replacing an unbounded string copy operation with a bounded one. At a system or network level, a mitigation may involve turning off a port or filtering traffic to prevent an attacker from accessing a vulnerability. This section discusses mitigation strategies for preventing or limiting vulnerabilities that result from integer errors.

As we have seen, integer vulnerabilities result from integer type range errors. For example, integer overflows occur when integer operations generate a value that is out of range for a particular integer type. Truncation errors occur when a value is stored in a type that is too small to represent the result. Conversions, particularly those resulting from assignment or casts, can result in values that are out of the range of the resulting type. Even the logic errors described in this chapter are the result of improper range checking.

Because all integer vulnerabilities are type range errors, type range checking—if properly applied—can eliminate all integer vulnerabilities. Languages such as Pascal and Ada allow range restrictions to be applied to any scalar type to form subtypes. Ada, for example, allows range restrictions to be declared on derived types using the range keyword:

```
type day is new INTEGER range 1..31;
```

The range restrictions are then enforced by the language runtime. The C programming language, however, lacks a similar mechanism, and ranged integer types are not likely to become part of the C Standard. Fortunately, some avoidance strategies can be used to reduce or eliminate the risk from integer type range errors.

### Integer Type Selection

The first step in developing secure code is to select the appropriate data types. An integer type provides a model of a finite subset of the mathematical set of integers. Select integer types that can represent the range of possible runtime values, and then ensure that these ranges are not exceeded. Unsigned integer values should be used to represent integer values that can never be negative, and signed integer values should be used for values that can become negative. In general, you should use the smallest signed or unsigned type that can fully represent the range of possible values for any given variable to conserve memory. When memory consumption is not an issue, you may decide to declare variables as signed int or unsigned int to minimize potential
