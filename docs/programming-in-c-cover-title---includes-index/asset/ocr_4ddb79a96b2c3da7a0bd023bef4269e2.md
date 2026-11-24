# Exercise Questions

# Conceptual Questions and Answers

# 1. What is a stream?

A stream is a continuous series of bytes that flows into or out of a program. Input and output from physical devices or from disk files are handled with streams.

Backward Reference: Refer Section 10.3 for a description on streams.

# 2. What are standard streams?

When a program is executed, the streams that are already open and are available to the program for use are known as standard streams. The C language provides the following five standard streams:

| Standard stream | Description | Associated file |
|---|---|---|
| stdin | Standard input | Keyboard |
| stdout | Standard output | Screen |
| stderr | Standard error | Screen |
| stdaux | Standard auxiliary | COM1: port |
| stdprn | Standard printer | LPT1: port |

Note that the streams stdaux and stdprn are not always defined because LPT1 and COM1 have no meaning under certain operating systems. However, the streams stdin, stdin and stderr are always defined. These streams need not be opened or closed.

# 3. What is meant by stream redirection?

Changing the source file or the target file of an open stream is known as stream redirection. Stream redirection is useful for changing the file attached to the standard streams stdin, stdout or stderr. A stream can be redirected by using the function freopen. The function freopen is declared in the header file stdio.h as:

```
FILE* freopen(const char *filename, const char *mode, FILE* stream);
```

The important points about the function freopen are as follows:

+   1. The function freopen opens the file whose name is the string pointed to by the argument filename and associates the stream pointed to by stream with it. The role of the argument mode is the same as in the function fopen.
+   2. If filename is a null pointer, the function freopen attempts to change the mode of the stream to that specified by the argument mode. The file associated with the stream remains the same.
+   3. The function freopen first attempts to close the file associated with the stream. Failure to close the stream is ignored. The error indicator flag and the end-of-file indicator flag for the stream are cleared (i.e. reset).

# 4. By default, the stream stdout writes characters to the screen. Can I make the stream stdout be printed somewhere other than the screen?

Yes, the stream stdout can be printed somewhere other than screen by redirecting it. The following piece of code illustrates the redirection of the stream stdout:

```
#include<stdio.h>
main()
```