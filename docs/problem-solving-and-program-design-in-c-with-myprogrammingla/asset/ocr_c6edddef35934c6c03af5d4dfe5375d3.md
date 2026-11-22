constructed in its own local variable. Figure 8.22 shows a poor rewrite of the `scanf` function from Fig. 8.15. Rather than requiring the calling function to provide space in which to construct the function result as the earlier `scanf` did (and as is the practice of the functions in the C string library), this faulty `scanf` returns a string built in local storage. As a consequence, the string that the `print` function tries to print is in a section of memory that neither `main` nor `print` has any legitimate right to access and that may be overwritten with new values at any moment. What makes this type of error particularly grievous is that on some C implementations it will compile and pass unit testing without creating any error in the output.

To avoid creation of such “time-bomb” functions that do not “blow up” until system integration tests, follow the pattern of the C string library and have any string functions you write require the calling module to provide as the first argument a variable in which to build the string result. Some ANSI C compilers will flag the error illustrated in Fig. 8.22.

A second error that creeps into C programs with string use is the misuse or neglect of the `&` operator. The fact that this operator is _not_ applied to strings or to any other whole arrays used as output arguments often leads beginning users of C to forget that the address-of operator must still be used on simple output arguments such as variables of type `int`, `char`, or `double`, as well as on single array elements of these types when used as output arguments.

Another problem that is common with string use is the overflow of character arrays allocated for strings. Since many string library functions just assume that the calling module has provided adequate space for whatever may need to be stored, calling these functions with inadequate storage causes errors that are really difficult to find. In Fig. 8.4, which is repeated here, we see such a situation.

| [0] | | | | [4] | | | | | [9] | space not allocated for dept: |
|---|---|---|---|---|---|---|---|---|---|---|
| M | A | T | H | , | 1 | 2 | 7 | 0 | . | T | R | , | 1 | 8 | 0 | 0 | \0 |

Execution of `scanf("%s%d%s%d", dept, &course_num, days, &stime);` on Entry of Invalid Data

Whatever was stored in the cells following array `dept` has just been overwritten. If that memory was being used for other program variables, their values will appear to change spontaneously.

The `scanf` function that we wrote as an example protects the calling function from string overflow by requiring an input argument telling how much space is available for the string result. This function takes care to prevent storage of a string that is too long. We encourage you to use protective functions like this in your string programs.

A relatively minor error that can lead to difficult bugs is forgetting that all strings end with the null character. The programmer must remember the null character both when allocating space for a string and when building a string one character at a time.

It is easy to slip and use equality or relational operators when comparing strings or the assignment operator for copying them. Remember to use `strcmp`