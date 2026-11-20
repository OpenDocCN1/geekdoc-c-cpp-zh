The first two lines were produced by the program, and the last line indicates how you can end the execution and close the command-line window. I won't show this last line of output from other console examples but it's always there.

# Program Comments

The first two lines in the program are comments. Comments are an important part of any program, but they're not executable code — they are there to help the human reader. The compiler ignores all comments. On any line of code, two successive slashes (//) that are not contained within a text string (you'll see what text strings are later) indicate that the rest of the line is a comment. You can see that several lines contain comments.

There's another form of comment bounded by /* and */. For example, the first line of the program could have been written:

```
/* Ex2_01.cpp */
```

A comment using // covers only the portion of the line following the two successive slashes, whereas the /* ... */ form defines whatever is enclosed between the /* and the */ as a comment, and this can span several lines. For example, you could write:

```
/*
Ex2_01.cpp
A Simple Program Example
*/
```

All four lines are comments and are ignored by the compiler. If you want to highlight some particular comment lines, you can embellish them:

```
//******************************************
* Ex2_01.cpp *
* A Simple Program Example *
******************************************/
```

As a rule, you should always comment your programs comprehensively. The comments should be sufficient for another programmer, or you at a later date, to understand the purpose of the code and how it works. I will often use more detailed comments in examples than you would in a production program.

# The #include Directive — Header Files

Following the comments, you have an #include directive:

```
#include <iostream>
```

This is called a directive because it directs the compiler to do something — in this case, to insert the contents of the file, iostream, that is identified between the angled brackets, <>, into the program source file before compilation. The iostream file is called a header file because it's invariably inserted in another source file. iostream is part of the standard C++ library and contains the definitions necessary to allow you to use input and output statements. If you hadn't include iostream into the program, it wouldn't compile, because you use output statements in the program that depend