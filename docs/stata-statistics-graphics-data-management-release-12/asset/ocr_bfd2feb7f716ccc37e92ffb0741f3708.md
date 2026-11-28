# Title

# [M-5] ferrortext() — Text and return code of file error code

# Syntax

```
string scalar ferrortext(real scalar ec)
real scalar freturncode(real scalar ec)
```

# Description

ferrortext(ec) returns the text associated with a file error code returned by, for instance, _fopen(), _fwrite(), _fstatus(), or any other file-processing functions that return an error code. See [M-5] fopen().

freturncode(ec) returns the Stata return code associated with the file error code.

# Remarks

Most file-processing functions abort with error if something goes wrong. You attempt to read a nonexisting file, or attempt to write a read-only file, and the file functions you use to do that, usually documented in [M-5] fopen(), abort with error. Abort with error means not only that the file function you called stops when the error arises but also that the calling function is aborted. The user is presented with a traceback log documenting what went wrong.

Sometimes you will want to write code to handle such errors for yourself. For instance, you are writing a subroutine for a command to be used in Stata, and, if the file does not exist, you want the subroutine to present an informative error message and exit without a traceback log but with a nonzero return code. Or in another application, if the file does not exist, that is not an error at all; your code will create the file.

Most file-processing functions have a corresponding underscore function that, rather than aborting, returns an error code when things go wrong. fopen() opens a file or aborts with error; _fopen() opens a file or returns an error code. The error code is sufficient for your program to take the appropriate action. One uses the underscore functions when the calling program will deal with any errors that might arise.

Let's take the example of simply avoiding traceback logs. If you code

```
fh = fopen(filename, "r")
```

and the file does not exist, execution aborts and you see a traceback log. If you code

```
if ((fh = fopen(filename, "r"))<0) {
    erprintf("%s\n", ferrortext(fh))
    exit(freturncode(fh))
}
```

execution still stops if the file does not exist, but this time, it stops because you coded exit(). You still see an error message, but this time, you see the message because you coded erprintf(). No traceback log is produced because you did not insert code to produce one. You could have coded _exit() if you wanted one.