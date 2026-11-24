If a definition requires more than one line, each line to be continued must end with a backslash character. After a name has been defined, it can be used anywhere in the file.

The # operator is permitted in #define directives that take arguments and is followed by the name of an argument to the macro. The preprocessor puts double quotation marks around the actual value passed to the macro when it's invoked. That is, it turns it into a character string. For example, the definition

```
#define printfln(x) printf ( "# x = %d\n", x)
```

with the call

```
printfln (count);
```

is expanded by the preprocessor into

```
printf ("count = %i\n", count);
```

or equivalently

```
printf ("count = %i\n", count);
```

The preprocessor puts a \ character in front of any " or \ characters when performing this stringizing operation. So, with the definition

```
#define str(x) # x
```

the call

```
str (The string "\t" contains a tab)
```

expands to the following:

```
"The string "\\t" contains a tab"
```

The ## operator is also allowed in #define directives that take arguments. It is preceded (or followed) by the name of an argument to the macro. The preprocessor takes the value passed when the macro is invoked and creates a single token from the argument to the macro and the token that follows (or precedes) it. For example, the macro definition

```
#define printx(n) printf ('%i\n', x ## n);
```

with the call

```
printx (5)
```

produces the following:

```
printf ('%i\n', x5);
```

The definition

```
#define printx(n) printf ('x" # n " = %i\n', x ## n);
```

with the call