```
}
/* close the files */
fclose (fin1);
fclose (fin2);
fclose (fout);
return EXIT_SUCCESS;
}
```

Line 6 checks whether enough arguments have been provided. Lines 9 and 11 open the input files. For fopen, the first argument is the name of the file (argv[1] or argv[2]). The second argument indicates whether the file is for reading or writing: "r" means reading; "w" means writing; "a" means appending. If fopen fails, then the program returns EXIT_FAILURE. Please remember to close all successfully opened files; otherwise, the program leaks memory allocated by fopen. At line 12, the program has failed to open the second file, and thus needs to close the first opened file before returning. Line 19 opens the file for writing because the second argument is "w". Please be careful when using "w". If the file already exists, this fopen will erase the content of the file. The condition at line 31 means "continue if one (or both) of the files still has numbers". This handles the situation when the two files have different numbers of integers. The variables in1ok and in2ok are updated at lines 35 and 39.

Note that when file reaches its end, fscanf returns EOF, and not zero. A common mistake at lines 35 and 39 is using == 0. Since EOF is -1, if we replace != 1 by == 0 at these two lines, the if conditions will not be satisfied. Thus, in1ok and in2ok will never become zero and the program will not stop. If the program reads successfully from at least one of the two files, the program writes the sum to the output file. Lines 33 and 34 reset the values to zero. This is necessary because one file may have already reached the end and calling fscanf will not update one of val1 and val2.

This program does not consider overflowing or underflowing of integers. What does this mean? When a program considers an integer variable, the size of the variable is fixed (dependent on the machine). Suppose an integer has 4 bytes, i.e., sizeof(int) is 4. One byte is 8 bits and each bit can hold either 0 or 1. Thus, a 4-byte integer can hold 32 bits, namely 2^32 possible values. The possible values include both positive and negative integers. An integer can hold a value between 2^31 - 1 (2147483647) and -2^31 (-2147483648). If a file contains a number greater than 2147483647 or smaller than -2147483648, this program does not work. Thus the behavior of the program is unspecified if the input numbers are too large or too small.

# 9.3 Read and Write Strings

How can a program read a string, for example, someone's name? There are several solutions. One solution uses fgetc reading one character at a time. Another solution uses fscanf with %s.

```
// CH09:fscanfstr.c
#include <stdio.h>
```