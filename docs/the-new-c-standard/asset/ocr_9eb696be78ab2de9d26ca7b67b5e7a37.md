# ### Commentary

There are no library subsets; C is a single implementation conformance level standard. However, although functions of the specified name may be present to link against, in translation phase 8, the functionality provided by an implementation's library may vary (including doing nothing and effectively being optional).

implicit implementation extensions

Some library functionality was known to be difficult, if not impossible, to implement on certain host environments. In these cases the library functions have minimal required functionality; for instance, signal handling.

The C Standard, unlike POSIX, does not prohibit the use of functions, macros, type definitions, and objects from other standards, but such libraries must not change the behavior of any of the C-defined library functionality.

# ### Other Languages

Cobol, SQL, and Pascal are multi-conformance level standards. They contain additional language constructs at each level. A program is defined to be at the level of the highest level construct it uses.

9) Thus, `int` can be replaced by a typedef name defined as `int`, or the type of `argv` can be written as `char **argv`, and so on.

footnote 9

# ### Commentary

The return type might also be specified as `signed int`. A typedef name in C is a synonym.

16.3.3 typedef is synonym

Some implementations choose to process a function called `main` differently from other function definitions (because of its special status as the function called on program startup). This wording makes it clear that the recognition of `main`, its return type, and arguments cannot be based on a textual match. Semantic analysis is required.

# ### C++

The C++ Standard does not make this observation.

# ### Coding Guidelines

Replacing one or more of these types by a typedef name suggests that the underlying type may change at some point. Gratuitous use of a typedef name is not worth a guideline recommending against it. Other uses are for a purpose and there is no reason for them to be the subject of a guideline.

# ## 5.1.2.2.3 Program termination

If the return type of the `main` function is a type compatible with `int`, a return from the initial call to the `main` function is equivalent to calling the `exit` function with the value returned by the `main` function as its argument;10)

main return equivalent to

footnote 10

# ### Commentary

The call to `exit` will invoke any functions that have been registered with the `atexit` function. This behavior is not the same as a return from `main` simply returning control to whatever startup function called it, which in turn calls `exit`. After `main` returns, any objects defined in it with automatic storage will no longer have storage reserved for them, rendering any access (i.e., in the functions registered with `atexit`) to them as undefined behavior.

# ### C90

Support for a return type of `main` other than `int` is new in C99.

# ### C++

The C++ wording is essentially the same as C90.

# ### Common Implementations

The value returned is often used as the termination status of the executed program in the host environment. Many host environments provide a mechanism for testing this status immediately after program termination.