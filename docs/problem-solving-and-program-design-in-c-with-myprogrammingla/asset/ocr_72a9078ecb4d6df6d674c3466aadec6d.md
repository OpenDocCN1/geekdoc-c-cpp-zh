```
FIGURE 7.17 (continued)
18.
19.         return (0);
20.     }
Enter the id and gpa for student 0: 5503 2.71
5503 2.71
Enter the id and gpa for student 1: 4556 3.09
4556 3.09
```

# Enumerated Types

Good solutions to many programming problems require new data types. For example, in a budget program you might distinguish among the following categories of expenses: entertainment, rent, utilities, food, clothing, automobile, insurance, and miscellaneous. ANSI C allows you to associate a numeric code with each category by creating an enumerated type that has its own list of meaningful values.

For example, the enumerated type expense_t has eight possible values:

```
typedef enum
{entertainment, rent, utilities, food, clothing,
automobile, insurance, miscellaneous}
expense_t;
```

Our new type name expense_t is used just as we would use a standard type such as int or double. Here is a declaration of variable expense_kind:

```
expense_t expense_kind;
```

Defining type expense_t as shown causes the enumeration constant entertainment to be represented as the integer 0, constant rent to be represented as integer 1, utilities as 2, and so on. Variable expense_kind and the eight enumeration constants can be manipulated just as one would handle any other integers. Figure 7.18 shows a program that scans an integer representing an expense code and calls a function that uses a switch statement to display the code meaning.

The scope rules for identifiers (see Section 6.4) apply to enumerated types and enumeration constants. Enumeration constants must be identifiers; they cannot be numeric, character, or string literals (e.g., "entertainment" cannot be a value for an enumerated type). We recommend that you place type definitions immediately after any #define and #include directives (see Fig. 7.18) so that you can use the types throughout all parts of your program. The reserved word typedef can be used to name many varieties of user-defined types. We will study some of these uses in Chapters 10 and 13.