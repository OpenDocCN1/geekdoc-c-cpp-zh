# MACRO CONSTANTS, VARIABLES, AND TYPES BY HEADER FILE (continued)

| Construct by Header File | Meaning |
| :--- | :--- |
| signal.h | |
| sig_atomic_t | Atomic entity type |
| SIG_DFL | Means that a signal should receive its "default" handling, which may cause the program to terminate |
| SIG_IGN | Means that a signal should be ignored, no action |
| SIG_ERR | Means that a signal code should be returned |
| | Each macro below stands for a standard signal: |
| SIGABRT | abnormal termination |
| SIGFPE | erroneous arithmetic operation |
| SIGILL | illegal computer instruction |
| SIGINT | interrupt or attention signal |
| SIGSEGV | invalid memory access |
| SIGTERM | a termination signal from a user or another program |
| stdio.h | Each macro below expands to values that can be used for parameter type in a call to setbuf indicating: |
| _IOFBF | fully buffered file |
| _IOLBF | line buffered file |
| _IONBF | unbuffered file |
| BUFSIZ | Default buffer size used by setbuf |
| EOF | Indicates that the end of a file has been reached |
| FILE | Type used to represent file control information |
| FILENAME_MAX | Maximum length for a file name |
| FOPEN_MAX | Number of streams that may be open simultaneously (at least 8) |
| fpos_t | A file position type |
| L_tmpnam | Size of an array large enough to hold a temporary file name string |
| | In the following, the constants below indicate from which point the offset should be measured: |
| SEEK_CUR | from the current position |
| SEEK_END | from the end of the file |
| SEEK_SET | from the beginning of the file |
| size_t | Type used for memory object sizes and repeat counts |
| stderr | Standard error output device |
| stdin | Standard input device |
| stdout | Standard output device |
| TMP_MAX | Maximum number of unique file names |
| stdlib.h | Constants defining exit conditions for call to exit function: |
| EXIT_FAILURE | abnormal program termination |
| EXIT_SUCCESS | normal program termination |
| MB_CUR_MAX | Maximum number of bytes used to represent a multibyte character in the current locale |
| RAND_MAX | Maximum value returned by rand function |
| div_t | Integer division return type |
| ldiv_t | Long integer division return type |