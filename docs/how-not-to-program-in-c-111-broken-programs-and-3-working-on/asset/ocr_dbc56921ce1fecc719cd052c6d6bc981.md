```
24 sscanf(line, "%c %d", oper, value);
```

The sscanf function takes pointers as its arguments. (Remember C doesn't check arguments for the correct type.) In this case, we gave sscanf a character and an integer. We should have given a pointer to a character and a pointer to an integer:

```
24 sscanf(line, "%c %d", &oper, &value);
```

# **Answer 96:** The program use raw I/O to do its work (using the read and write system calls). This program does one raw read and raw write for each character. Operating calls are expensive, and this program uses 2 (one read and one write) per byte copied.

To speed up the program, cut down on the operating system calls. This can be done two ways:

+   1. Use the buffered I/O system by making the input and output fstreams instead of file descriptors.

+   2. Read and write more than one character at a time.

# **Answer 97:** The problem is the statement:

```
for (index = 0; string[index] != '\0'; ++index)
/* do nothing */
return (index);
```

There is no semicolon after the /* do nothing */ statement.

The return is part of the for statement. The code should look like this after it is indented properly:

```
for (index = 0; string[index] != '\0'; ++index)
    /* do nothing */
    return (index);
```

From this code section we can see that the first time through, the for loop index will be zero and the return taken. That's why all the strings are of zero length.

What the programmer wanted was:

```
for (index = 0; string[index] != '\0'; ++index)
    /* do nothing */;
return (index);
```

# **Answer 98:** The problem is that class is allocated not by the C++ new operator, but instead uses the old style C malloc operator. This creates the space for the class without calling the constructor.

Then just to add insult to injury, memset is called to zero the class.