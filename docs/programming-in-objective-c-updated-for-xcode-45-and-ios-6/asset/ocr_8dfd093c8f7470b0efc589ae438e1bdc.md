# Conditional Compilation

As you can see here, you are allowed to put one or more spaces after the # that begins a preprocessor statement.

The #ifdef, #else, and #endif statements behave as you would expect. If the symbol specified on the #ifdef line has been already defined—through a #define statement or through the command line when the program is compiled—the compiler processes lines that follow up to a #else, #elif, or #endif, otherwise, they are ignored.

To define the symbol POWER_PC to the preprocessor, the statement

```
#define POWER_PC 1
```

or even just

```
#define POWER_PC
```

will suffice. As you can see, no text at all has to appear after the defined name to satisfy the #ifdef test. The compiler also permits you to define a name to the preprocessor when the program is compiled by using a special option to the compiler command. The command line

```
gcc -framework Foundation -D POWER_PC program.m -
```

defines the name POWER_PC to the preprocessor, causing all #ifdef POWER_PC statements inside program.m to evaluate as TRUE (note that you must type the -D POWER_PC before the program name on the command line). This technique enables you to define names without having to edit the source program.

In Xcode, you add new defined names and specify their values by selecting Add User-Defined Setting under Project Settings.

The #ifndef statement follows along the same lines as the #ifdef. This statement is used in a similar way, except that it causes the subsequent lines to be processed if the indicated symbol is not defined.

As already mentioned, conditional compilation is useful when debugging programs.

You might have many printf calls embedded in your program that are used to display intermediate results and trace the flow of execution. You can turn on these statements by conditionally compiling them into a program if a particular name, such as DEBUG, is defined. For example, you could use a sequence of statements such as the following to display the value of some variables only if the program had been compiled with the name DEBUG defined:

```
#ifdef DEBUG
NSLog (@"User name = %s, id = %i", username, userid);
#endif
```

You might have many such debugging statements throughout the program. Whenever the program is being debugged, it can be compiled with the DEBUG defined to have all the debugging statements compiled. When the program is working correctly, it can be recompiled without DEBUG defined. This has the added benefit of reducing the size of the program because all your debugging statements are not compiled in.