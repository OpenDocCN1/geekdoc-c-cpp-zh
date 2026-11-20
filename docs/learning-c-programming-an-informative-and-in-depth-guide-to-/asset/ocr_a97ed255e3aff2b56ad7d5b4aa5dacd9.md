# # Chapter 7: Pre-processor

# ## 7.1: About Pre-processor

The C processor is a microprocessor used by the C compiler to alter your program before it is compiled. The C compiler automatically invokes it. This program is a phrase processor because it enables you to create macros and short abbreviations for lengthier structures.

![](bbox=[0.27, 0.29, 0.73, 0.48])

The C preprocessor offers four distinct facilities you may utilize in whatever way you see appropriate. These are as follows:

+   - Including header files in the package are files containing declarations that may be imported into your application as needed.
+   - Expansion at the macro level. Macros, which are acronyms for arbitrary bits of C code, may be defined, and then the C processor will swap the macros with the definitions of the macros throughout the program.
+   - Conditional compilation is a kind of compilation in which one or more conditions are met. You may include or omit program portions based on various circumstances using specific preprocessing directives.
+   - Line control is a kind of command. Use line command to tell the compiler where every other source line