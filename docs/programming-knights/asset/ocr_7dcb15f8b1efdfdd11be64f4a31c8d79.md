A string literal is represented in double quotes, as we've already seen. For now, we will only use string literals in print statements. When we get to the chapter on strings, they will be used for other purposes as well.

# 6.12 Program Style and Documentation

# Comments

As previously mentioned, comments are ignored by the compiler, but are included to make a program easier to read for both the author and others who read the program. A header comment should always be at the beginning of every .c file. In addition, comments should be included all throughout the body of a C program explaining what each portion of the program does. A good rule of thumb is to have at least one comment every five to ten lines of code. (This rule most likely varies some, depending on the intended audience. More experienced programmers probably prefer fewer comments than inexperienced ones.)

Comments allow the programmer to get reacquainted with his code quickly, if he hasn't seen it in a while. They also allow a new programmer on a project to get up to speed on the current state of the program more quickly. In industry, it's typical for multiple people to work on the same program, and for one person to take over a portion of a program from someone who moves onto a different position.

Extra comments should always be included for any segments of code that operate unusually or any problems the current code may have. The latter comments are critical, so future programmers on a project know exactly what doesn't work so they can work on fixing those issues instead of having to rediscover those on their own. Finally, a standard practice is to leave comments to one's self indicating what code needs to be added to an unfinished program.

In addition to the style of comments already discussed that allow for one line of comments, we can also make a comment for multiple lines. To do so, indicate the start of the comment with the following adjacent symbols:

```
/*
```

Everything following these two symbols is a comment that can only be terminated by the same symbols in reverse order:

```
*/
```

All of the complete program examples in this book will contain comments. Both styles of comments (single line and multi-line) will be used.