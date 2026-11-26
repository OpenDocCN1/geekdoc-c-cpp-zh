# 13.3 ERR33-C. Detect and handle standard library errors

The majority of the standard library functions, including I/O functions and memory allocation functions, return either a valid value or a value of the correct return type that indicates an error (for example, -1 or a null pointer). Assuming that all calls to such functions will succeed and failing to check the return value for an indication of an error is a dangerous practice that may lead to unexpected or undefined behavior when an error occurs. It is essential that programs detect and appropriately handle all errors in accordance with an error-handling policy, as discussed in ERR00-C. Adopt and implement a consistent and comprehensive error-handling policy.

The successful completion or failure of each of the standard library functions listed in the following table shall be determined either by comparing the function's return value with the value listed in the column labeled "Error Return" or by calling one of the library functions mentioned in the footnotes.

# Standard Library Functions

| Function | Successful Return | Error Return |
|---|---|---|
| aligned_alloc() | Pointer to space | NULL |
| asctime_s() | 0 | Nonzero |
| at_quick_exit() | 0 | Nonzero |
| atexit() | 0 | Nonzero |
| bsearch() | Pointer to matching element | NULL |
| bsearch_s() | Pointer to matching element | NULL |
| btowc() | Converted wide character | WEOF |
| c16rtomb() | Number of bytes | (size_t)(-1) |
| c32rtomb() | Number of bytes | (size_t)(-1) |
| calloc() | Pointer to space | NULL |
| clock() | Processor time | (clock_t)(-1) |
| cnd_broadcast() | thrd_success | thrd_error |
| cnd_init() | thrd_success | thrd_nomem OR thrd_error |
| cnd_signal() | thrd_success | thrd_error |
| cnd_timedwait() | thrd_success | thrd_timedout OR thrd_error |
| cnd_wait() | thrd_success | thrd_error |
| ctime_s() | 0 | Nonzero |
| fclose() | 0 | EOF (negative) |
| fflush() | 0 | EOF (negative) |