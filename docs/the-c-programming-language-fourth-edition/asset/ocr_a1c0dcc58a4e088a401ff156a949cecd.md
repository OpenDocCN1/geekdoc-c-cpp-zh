the type of argv is char*[argc+1]. The name of the program (as it occurs on the command line) is passed as argv[0], so argc is always at least 1. The list of arguments is zero-terminated; that is, argv[argc]==0.

For example, for the command

```
dc 150/1.1934
```

ptg10564057

the arguments have these values:

```
argc:
2
argv:
0
"dc"
"150/1.1934"
```

Because the conventions for calling main() are shared with C, C-style arrays and strings are used.

The idea is to read from the command string in the same way that we read from the input stream. A stream that reads from a string is unsurprisingly called an istringstream (§38.2.2). So to calculate expressions presented on the command line, we simply have to get our Token_stream to read from an appropriate istringstream:

# 254 Expressions

# Chapter 10

```
Token_stream ts {cin};
```