
## THEORETICAL FOUNDATIONS

### Metalanguages

![](img/072322c3be4443731901ac3fb2a79d1a_74_0.png)

Metalanguage is the word language with the prefix *meta*, which means “beyond” or “more comprehensive.” In other words, a metalanguage is a language that goes beyond a normal language by allowing us to speak precisely about that language. It is a language for talking about languages.

One of the first compiler-oriented metalanguages was the *Backus–Naur Form* (BNF), which is named for John Backus and Peter Naur, who developed it in 1960. BNF is an extremely simple language. When we say simple, however, we mean that the metalanguage itself has very few symbols and rules. Unfortunately, that simplicity forces each syntax definition to be written using many symbols, so that it becomes long and difficult to read. In this book, we use another metalanguage, called a syntax template. Syntax templates show at a glance the form of a C++ construct.

One final note: Metalanguages show only how to write instructions that the compiler can translate. They do not define what those instructions do (their semantics). Formal languages for defining the semantics of a programming language exist, but they are beyond the scope of this text. Throughout this book, we will describe the semantics of C++ in English.

### Syntax Templates

In this book, we write the syntax rules for C++ using a metalanguage called a *syntax template*. A syntax template is a generic example of the C++ construct being defined. Graphic conventions show which portions are optional and which portions can be repeated. A boldface word or symbol is a literal word or symbol in the C++ language. A nonboldface word can be replaced by another template. A curly brace is used to indicate a list of items, from which one item can be chosen.

Let’s look at an example. This template defines an identifier in C++:

![](img/072322c3be4443731901ac3fb2a79d1a_74_1.png)

The shading indicates a part of the definition that is optional. The three dots (. . .) mean that the preceding symbol or shaded block can be repeated. Thus an identifier in C++ must begin with a letter or underscore and is optionally followed by one or more letters, underscores, or digits.

Remember that a word not in boldface type can be replaced with another template. Here are the templates for Letter and Digit:

![](img/072322c3be4443731901ac3fb2a79d1a_75_0.png)

In these templates, the braces again indicate lists of items from which any one item can be chosen. So a letter can be any one of the uppercase or lowercase letters, and a digit can be any of the numeric characters 0 through 9.

Now let's look at the syntax template for the C++ main function:

```
int main()
{
    Statement
}
```

The main function begins with the word int, followed by the word main and then left and right parentheses. This first line of the function is the heading. After the heading, the left brace signals the start of the statements in the function (its body). The shading and the three dots indicate that the function body consists of zero or more statements. (In this diagram we have placed the three dots vertically to suggest that statements usually are arranged vertically, one above the next.) Finally, the right brace indicates the end of the function.

In principle, the syntax template allows the function body to have no statements at all. In practice, the body should include a return statement because the word int in the function heading states that main returns an integer value. Thus the shortest C++ program possible is

```
int main()
{
    return 0;
}
```

As you might guess, this program does absolutely nothing useful when executed!

As we introduce C++ language constructs throughout the book, we use syntax templates to display the proper syntax. When you finish this chapter, you should know something about the syntax and semantics of statements in C++ to write simple programs. But before we can talk about writing statements, we must look at how names are written in C++ and at some of the elements of a program.

### Naming Program Elements: Identifiers

As we noted in our discussion of metalanguages, identifiers are used in C++ to name things—things such as subprograms and places in the computer’s memory. Identifiers are made up of letters (A–Z, a–z), digits (0–9), and the underscore character ( _ ), but must begin with a letter or underscore.

Remember that an identifier must start with a letter or underscore:

![](img/072322c3be4443731901ac3fb2a79d1a_76_0.png)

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

The LeapYear program in Chapter 1 uses the programmer-defined identifiers in the following list. (Most of the other identifiers in the program are C++ reserved words.) Notice that we chose the names to convey how the identifiers are used.

| Identifier | How It Is Used |
| :--- | :--- |
| year | Year to be tested |
| IsLeapYear | Whether year is a leap year |

### MATTERS OF STYLE Using Meaningful, Readable Identifiers

The names we use to refer to things in our programs are totally meaningless to the computer. The computer behaves in the same way whether we call the value 3.14159265 pi or cake, as long as we always call it the same thing. However, it is much easier for someone to figure out how a program works if the names we choose for elements actually tell something about them. Whenever you have to make up a name for something in a program, try to pick one that is meaningful to a person reading the program.

C++ is a case-sensitive language, which means that it considers uppercase letters to be different from lowercase letters. The identifiers

```
PRINTOPPORTION printopportion pRIntToPpOrtIOn PrintTopPortion
```

are four distinct names and are not interchangeable in any way. As you can see, the last of these forms is the easiest to read. In this book, we use combinations of uppercase letters, lowercase letters, and underscores in identifiers. We explain our conventions for choosing between uppercase and lowercase as we proceed through this chapter.

![](img/072322c3be4443731901ac3fb2a79d1a_77_0.png)

Now that we've seen how to write identifiers, let's look at some of the things that C++ allows us to name.

### Data and Data Types

A computer program operates on data (stored internally in memory, stored externally on disk, or input from a device such as keyboard, scanner, network, or electrical sensor) and produces output. In C++, each piece of data must be of a specific data type. The data type determines how the data is represented in the computer and the kinds of processing the computer can perform on it.

> Data type A specific set of data values, along with a set of operations on those values.

Some types of data are used so frequently that C++ defines them for us. Examples of these standard (or built-in) types include int (for working with integer numbers), float (for working with real numbers having decimal points), and char (for working with character data). Additionally, C++ allows programmers to define their own data types—known as programmer-defined (or user-defined) types. Beginning in Chapter 10, we show you how to define your own data types.
