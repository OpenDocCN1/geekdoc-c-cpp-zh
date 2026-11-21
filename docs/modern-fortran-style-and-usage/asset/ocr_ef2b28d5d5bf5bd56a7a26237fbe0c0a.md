# # 3. Formatting Conventions

# ## 3.1 Source Form

+   6. Always use free source form.

Fortran 90 introduced free source form. We recommend that it always be used in new code. Free source form offers a number of advantages over the older fixed source form code:

+   - Free source form is more compatible with modern interactive input devices than fixed form. The maximum line length is 132 characters, compared to the older limit of 72 characters. This reduces the possibility of text exceeding the limit, which could lead the compiler to misinterpret names.
+   - Line continuations in free form are performed by using a trailing ampersand character, &, rather than entering a character in column 6 of the following line. As an additional visual reminder and safeguard, a leading ampersand, placed in any column, is also allowed to precede the remaining source code.
+   - In fixed source form, the first six columns are reserved for statement labels, with column 1 also used to indicate comment lines. In modern code, using structured control statements, statement labels are rare. The first five columns are therefore wasted because they are rarely used. These last two features, combined with the next, provide much greater flexibility laying out the code.
+   - In free source form, any statement can begin in column 1. Free source form always uses the “in-line” comment style, indicated by using an exclamation mark. In-line comments can begin in any column. Here is the same code in fixed format and in free format:

```
```
C FIXED SOURCE FORM COMMENT
    DO 10, I = 1, SIZE (DTARR)
10 CONTINUE
```
```

```
```
! Free format comment
do, i=1, size (dtarr) ! comments begin in any column
...
end do
```
```

With free source form, the concept of “significant blanks” was introduced. In fixed source form, blanks were insignificant in most contexts. This could lead to code that was very difficult to read. For example, statement