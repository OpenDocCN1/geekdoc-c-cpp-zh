In Example 1 of Table 11.5, we use fopen to open our input files, and we store the file pointers returned by fopen in variables of type FILE*. Notice that the form of the call to fopen for opening a binary file differs from the call for opening a text file only in the value of the mode (second argument). In fact, even this difference is optional. Also, notice that the type of the file pointer does not vary. We see a similar situation in the opening of output files in Example 2. One consequence of this similarity is that the ability of the C compiler and run-time support system to detect misuse of a file pointer is severely limited. It is the programmer's responsibility to keep track of which type of file each file pointer accesses and to use the right I/O function at the right time.

In Examples 3 and 4 of Table 11.5, we compare input/output of a user-defined structure type as it is done with text and binary files. In Examples 5 and 6, we see input/output of an array of type double values. In the text file code, array elements are scanned or written one at a time in an indexed loop. When we use a binary file, we can fill the array from or copy it to the file using just one call to fread or fwrite. We see that the calls used to read/write array nums provide the size of one array element as the second argument to fread or fwrite and the number of array elements to process as the third argument. Example 7 demonstrates partially filling array nums and setting n to the number of elements filled. Example 8 shows that all files—binary or text, input or output—are closed in the same way.

# EXERCISES FOR SECTION 11.2

Self-Check

+   1. Assume the environment shown, and complete the statements that follow so that they are valid:

```
#define NAME_LEN 50
#define SIZE 30

typedef struct {
    char name[NAME_LEN];
    int age;
    double income;
} person_t;

. . .
int num_err[SIZE];
person_t *nums;
FILE *nums_inp, *psn_inp, *psn_out, *nums_output;
/* binary files */
```