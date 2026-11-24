function heading states that main returns an integer value. Thus the shortest C++ program possible is

```
int main()
{
    return 0;
}
```

As you might guess, this program does absolutely nothing useful when executed!

As we introduce C++ language constructs throughout the book, we use syntax templates to display the proper syntax. When you finish this chapter, you should know something about the syntax and semantics of statements in C++ to write simple programs. But before we can talk about writing statements, we must look at how names are written in C++ and at some of the elements of a program.

# Naming Program Elements: Identifiers

As we noted in our discussion of metalanguages, identifiers are used in C++ to name things—things such as subprograms and places in the computer’s memory. Identifiers are made up of letters (A–Z, a–z), digits (0–9), and the underscore character ( _ ), but must begin with a letter or underscore.

Remember that an identifier must start with a letter or underscore:

![](bbox=[0.07, 0.49, 0.3, 0.59])

(Identifiers beginning with an underscore have special meanings in some C++ systems, so it is best to begin an identifier with a letter.) Here are some examples of valid identifiers:

sum_of_squares J9 box_22A GetData B1n3d4 count

And here are some examples of invalid identifiers and the reasons why they are invalid:

| Invalid Identifier | Explanation |
|---|---|
| 40Hours | Identifiers cannot begin with a digit. |
| Get Data | Blanks are not allowed in identifiers. |
| box-22 | The hyphen (-) is a math symbol (minus) in C++. |
| cost_in_$ | Special symbols such as $ are not allowed. |
| int | The word int is predefined in the C++ language. |

The last identifier in the table, int, is an example of a reserved word. Reserved words are words that have specific uses in C++; you cannot use them as programmer-defined identifiers. Appendix A lists all of the reserved words in C++.

The LeapYear program in Chapter 1 uses the programmer-defined identifiers in the following list. (Most of the other identifiers in the program

Identifier A name associated with a function or data object and used to refer to that function or data object

Reserved word A word that has special meaning in C++; it cannot be used as a programmer-defined identifier