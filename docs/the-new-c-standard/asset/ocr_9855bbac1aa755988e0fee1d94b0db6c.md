# C90

The C90 Standard did not contain the words “(at the start of translation phase 4)”, which were added by the response to DR #144.

# C++

Like C90, the C++ Standard does not specify the start of translation phase 4.

1857 and-is-ended-by-the-next The last token in the sequence is the first new-line character that follows the first token in the sequence. 140)

# Commentary

The wording was changed, and this sentence formed, by the response to DR #303.

1858 A new-line character ends the preprocessing directive even if it occurs within what would otherwise be an invocation of a function-like macro.

# Commentary

In the following:

```
#define M_l(a, b) (a) + (b)
#if M_l(1,
2) == 3
#endif
void f(void)
{
int loc = M_l(1,
2); /* No end-of-line syntax requirements here. */
}
```

the #if preprocessing directive visually spans more than one line. The fact that the macro invocation M_l is split across two physical lines does not alter the requirements on this preprocessing directive (and a translator required to generate a diagnostic). However, the following example is a rather unusual case:

```
#define M_l(a, b) (a) + (b)
#if M_l(1, /* Comment about the first argument.
Comment about the second argument */ 2) == 3
#endif
```

in that the comment is replaced by one space character and the new-line character seen by translation phase 4 is the one that occurs after the preprocessing token 3 (i.e., the code is conforming).

# C90

This wording was not in the C90 Standard, and was added by the response to DR #017.

# C++

Like the original C90 Standard, the C++ Standard does not explicitly specify this behavior. However, given that vendors are likely to use a preprocessor that is identical to the one used in their C product (or the one that used to be used, if they no longer market a C product), it is unlikely that the behaviors seen in practice will be different.

1859 140) Thus, preprocessing directives are commonly called “lines”.

# Commentary

The common developer usage is for the term lines to refer to any sequence of characters terminated by a new-line, i.e., the use is not specific, in the developer community, to preprocessing directives.