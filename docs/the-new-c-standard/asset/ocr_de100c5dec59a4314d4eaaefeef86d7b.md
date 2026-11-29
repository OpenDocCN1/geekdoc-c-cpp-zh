# ## Example

```
```
 1  #include <stdio.h>
 2
 3  void f(void)
 4  {
 5    printf("??s"\);  /* Prints # # */
 6    printf("??n"\);  /* Prints ??n */
 7    printf("?7?s"\);  /* Prints ??s */
 8  }
```
```

# ## Usage

The visible form of the `.c` files contain 8 trigraphs (.h 0).

+   2. Each instance of a backslash character (`\`) immediately followed by a *new-line* character is deleted, splicing physical source lines to form logical source lines.

# ### Commentary

This process is commonly known as *line splicing*. The preprocessor grammar requires that a directive exists on a single logical source line. The purpose of this rule is to allow multiple physical source lines to be spliced to form a single logical source line so that preprocessor directives can span more than one line. Prior to the introduction of string concatenation, in C90, this functionality was also used to create string literals that may have been longer than the physical line length, or could not be displayed easily by an editor.

Emailing source code is now common. Some email programs limit the number of characters on a line and will insert line breaks if this limit is exceeded. Human-written source might not form very long lines, but automatically generated source can sometimes contain very long identifier names.

# #### C++

The first sentence of 2.1p2 is the same as C90.

The following sentence is not in the C Standard:

> > *If, as a result, a character sequence that matches the syntax of a universal-character-name is produced, the behavior is undefined.*

```
```
 1  #include <stdio.h>
 2
 3  int \uIF,  /* Undefined behavior */
 4  SF;        /* defined behavior */
 5
 6  void f(void)
 7  {
 8    printf("\u0123"); /* No UCNs. */
 9    printf("\u0123");  /* same as above, no UCNs */
10    0123; /* undefined, character sequence that matches a UCN */
11  }
```
```

# ## Common Implementations

Some implementations use a fixed-length buffer to store logical source lines. This does not necessarily imply that there is a fixed limit on the maximum number of characters on a line. But encountering a line longer than the input buffer can complicate the generation of log files and displaying the input line with any associated diagnostics. Both quality-of-implementation issues are outside the scope of the standard.