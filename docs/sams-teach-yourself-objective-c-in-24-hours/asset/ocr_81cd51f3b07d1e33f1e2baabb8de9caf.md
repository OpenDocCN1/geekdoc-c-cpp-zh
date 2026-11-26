enables you to write code such as

```
x = pi * 2;
```

Before compilation begins, that line of code is converted to

```
x = 3.14159265 * 2;
```

Another form of macro definition enables you to define a function-like macro in which one or more values are included in the macro. You can supply values in your code as you invoke the macro.

# TIP

> Although macro definitions are convenient ways for hard-coding unchanging values such as pi, they are also used as flags to indicate the presence or absence of certain features.

When used in this way, all you care about is whether or not a certain identifier has been defined as a macro. Thus the line

```
#ifdef pi
```

merely tells you whether or not pi has been defined as a macro. It tells you nothing about its value. When used as a flag in this way, a section of code is typically processed or not based on whether or not some identifier is defined. You can use both #ifdef or #ifndef depending on whether you want to test the positive or negative outcome.

You introduce the conditional with a test such as the one shown earlier. You then follow it with lines of code (the controller text) and #endif statement as in the following:

```
#ifdef pi
//do something with pi
#endif
```

All of this is standard C practice, and, in fact, it is common in one form or another in almost every programming language today.

# Looking at Prefix Headers

You now know enough to look at the prefix headers. They are automatically prefixed to all source files. They're a good place to insert customized logging macros that you may create as well as global version controls. They often check to see if something is defined; if it is, certain files are imported. The prefix headers are part of the templates, and the versioning and importing in them can be used in most cases without modification.