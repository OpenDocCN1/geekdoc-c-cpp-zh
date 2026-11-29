The definition of 1paren in C90 was:

```
1paren:
    the left-parentheses character without preceding white-space
```

# C++

The C++ Standard specifies the same syntax as the C90 Standard (16p1).

# Other Languages

While most assembly languages support some form of preprocessor, few high-level languages include one (Lisp, PL/I do). [170] A conditional compilation mechanism was recently added to the Fortran Standard[661] (it is specifically aimed at conditional compilation and does not offer macro processing functionality).

While many versions of Unix include a preprocessor that is independent of the C preprocessor (i.e., m4[1425]), it has never achieved wide usage (this reason was given for its exclusion from the POSIX Standard). A few other stand-alone preprocessors (often called macro processors) have also been written (e.g., ML/I[169]).

Some non-C preprocessors use the character $ or % rather than #.

# Common Implementations

Because of the relative simplicity of the preprocessor grammar most implementations do not use a table-driven parser approach, but rather process the directives on an ad hoc basis. Some preprocessors operate at a higher level than individual tokens e.g., taking syntax into account.[517,1502]

The base document did not support the preprocessing directive #elif or #defined. Support for this functionality was added during the early evolution of C.[1199] Also early implementations supported trailing tokens on the same line as preprocessing directives #endif MACRO_NAME and some implementations[1370] continue to provide an option to support this functionality. Some early translators did not permit white-space between # and define Some also required the # to be the first character on the line gcc supported ... In macro definitions prior to C99. The syntax used was to give the varying arguments a (developer chosen) name, for instance in:

```
#define debug(file, format, args...) fprintf(file, format, args)
```

following the parameter args with ... specifies that it takes a variable number of arguments. These variable arguments are substituted however the named parameter appears in the replacement list (just like other parameters).

The Unix System V C compiler[1425] (plus gcc and others) supports creation and use of what it calls assertions. For instance, (the # before an identifier signaling its status as a predicate):

```
1 /* assert predicate(token-sequence) */
2
3 #assert derek (is_male) /* Associate the answer is_male with the predicate derek. */
4
5 /* #if #predicate(token-sequence) */
6
7 #if #derek(is_female) /* Evaluates to false. */
8 #endif
9
10 /* Implementations supporting these kinds of assertions usually
11 define the predicates system (with answers such as svr4, mach, posix,
12 hpux, etc.), and cpu (with answers such as i386, sparc, m68k, etc.).
13 */
14 #if #cpu(sparc)
15 /* ... */
16 #elif #cpu(i386)
17 /* ... */
18 #endif
```