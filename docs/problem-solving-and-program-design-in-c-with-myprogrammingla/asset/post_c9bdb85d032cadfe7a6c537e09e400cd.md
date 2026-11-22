
## #define Directive for Creating Constant Macros

> SYNTAX: #define NAME value
> 
> EXAMPLES: #define MILES_PER_KM 0.62137
> #define PI 3.141593
> #define MAX_LENGTH 100
> 
> INTERPRETATION: The C preprocessor is notified that it is to replace each use of the identifier NAME by value. C program statements cannot change the value associated with NAME.

## Function main

The two-line heading

```
int
main(void)
```

marks the beginning of the main function where program execution begins. Every C program has a main function. The remaining lines of the program form the body of the function, which is enclosed in braces: { , }.

> declarations the part of a program that tells the compiler the names of memory cells in a program
> 
> executable statements program lines that are converted to machine language instructions and executed by the computer

A function body has two parts: declarations and executable statements. The declarations tell the compiler what memory cells are needed in the function (for example, miles and kms in Fig. 2.1). To create this part of the function, the programmer uses the problem data requirements identified during problem analysis. The executable statements (derived from the algorithm) are translated into machine language and later executed.

The main function contains punctuation and special symbols (*, =). Commas separate items in a list, a semicolon appears at the end of several lines, and braces ({ , }) mark the beginning and end of the body of function main.

> main Function Definition
> 
> SYNTAX: int
> main(void)
> {
> function body
> }
> 
> (continued)

```
EXAMPLE: int
main(void)
{
printf("Hello world\n");
return (0);
}
```

INTERPRETATION: Program execution begins with the main function. Braces enclose the main function body, which contains declarations and executable statements. The line int indicates that the main function returns an integer value (0) to the operating system when it finishes normal execution. The symbols (void) indicate that the main function receives no data from the operating system before it begins execution.

## Reserved Words

Each line of Fig. 2.1 contains a number of different words classified as **reserved words**, identifiers from standard libraries, and names for memory cells. All the reserved words appear in lowercase; they have special meaning in C and cannot be used for other purposes. A complete list of ANSI C reserved words is found in Appendix E. Table 2.1 describes the reserved words in Fig. 2.1.

reserved word a word that has special meaning in C

## Standard Identifiers

The other words in Fig. 2.1 are identifiers that come in two varieties: standard and user-defined. Like reserved words, **standard identifiers** have special meaning in C. In Fig. 2.1, the standard identifiers **printf** and **scanf** are names of operations defined in the standard input/output library. Unlike reserved words, standard identifiers can be redefined and used by the programmer for other purposes—however, we don't recommend this practice. If you redefine a standard identifier, C will no longer be able to use it for its original purpose.

standard identifier a word having special meaning but one that a programmer may redefine (but redefinition is not recommended!)

| Reserved Word | Meaning |
|---|---|
| int | integer; indicates that the main function returns an integer value |
| void | indicates that the main function receives no data from the operating system |
| double | indicates that the memory cells store real numbers |
| return | returns control from the main function to the operating system |

## User-Defined Identifiers

We choose our own identifiers (called _user-defined identifiers_) to name memory cells that will hold data and program results and to name operations that we define (more on this in Chapter 3). The first user-defined identifier in Fig. 2.1, KMS_PER_MILE, is the name of a constant macro.

You have some freedom in selecting identifiers. The syntax rules and some valid identifiers follow. Table 2.2 shows some invalid identifiers.

- 1. An identifier must consist only of letters, digits, and underscores.
- 2. An identifier cannot begin with a digit.
- 3. A C reserved word cannot be used as an identifier.
- 4. An identifier defined in a C standard library should not be redefined.*

## Valid Identifiers

```
letter_1, letter_2, inches, cent, CENT_PER_INCH, Hello, variable
```

Although the syntax rules for identifiers do not place a limit on length, some ANSI C compilers do not consider two names to be different unless there is a variation within the first 31 characters. The two identifiers

```
per_capita_meat_consumption_in_1980
per_capita_meat_consumption_in_1995
```

would be viewed as identical by a C compiler that considered only the first 31 characters to be significant.

Table 2.3 lists the category of each identifier appearing in the main function of Fig. 2.1.

| Invalid Identifier | Reason Invalid |
|---|---|
| 1letter | begins with a digit |
| double | reserved word |
| int | reserved word |
| TWO*FOUR | character * not allowed |
| joe's | character ' not allowed |

*Rule 4 is actually advice from the authors rather than ANSI C syntax.

## TABLE 2.3 Reserved Words and Identifiers in Fig. 2.1

| Reserved Words | Standard Identifiers | User-Defined Identifiers |
|---|---|---|
| int, void | printf, scanf | KMS_PER_MILE, main |
| double | | miles, kms |
| return | | |

## Uppercase and Lowercase Letters

The C programmer must take great care in the use of uppercase and lowercase letters because the C compiler considers such usage significant. The names Rate, rate, and RATE are viewed by the compiler as different identifiers. Adopting a consistent pattern in the way you use uppercase and lowercase letters is helpful to the readers of your programs. You will see that all reserved words in C and the names of all standard library functions use only lowercase letters. One style that has been widely adopted in industry uses all uppercase letters in the names of constant macros. We follow this convention in this text; for other identifiers, we use all lowercase letters.

## Program Style Choosing Identifier Names

We discuss program style throughout the text in displays like this one. A program that “looks good” is easier to read and understand than one that is sloppy. Most programs will be examined or studied by someone other than the original programmers. In industry, programmers spend considerably more time on program maintenance (that is, updating and modifying the program) than they do on its original design or coding. A program that is neatly stated and whose meaning is clear makes everyone’s job simpler.

Pick a meaningful name for a user-defined identifier, so its use is easy to understand. For example, the identifier salary would be a good name for a memory cell used to store a person’s salary, whereas the identifier s or bagel would be a bad choice. If an identifier consists of two or more words, placing the underscore character (_) between words will improve the readability of the name (dollars_per_hour rather than dollarsperhour).

Choose identifiers long enough to convey your meaning, but avoid excessively long names because you are more likely to make a typing error in a longer name. For example, use the shorter identifier lbs_per_sq_in instead of the longer identifier pounds_per_square_inch.

If you mistype a name so that the identifier looks like the name of another memory cell, often the compiler cannot help you detect your error. For this reason and to avoid confusion, do not choose names that are similar to each other. Especially avoid selecting two names that are different only in their use of uppercase and lowercase letters, such as LARGE and large. Also try not to use two names that differ only in the presence or absence of an underscore (x_coord and xcoord).

## EXERCISES FOR SECTION 2.1

### Self-Check

- 1. Which of the following identifiers are (a) C reserved words, (b) standard identifiers, (c) conventionally used as constant macro names, (d) other valid identifiers, and (e) invalid identifiers?
  - void MAX_ENTRIES double time G Sue's
  - return print xyz123 part# "char" #insert
  - this_is_a_long_one
- 2. Why should `e (2.7182818)` be defined as a constant macro?
- 3. What part of a C implementation changes the text of a C program just before it is compiled? Name two directives that give instructions about these changes.
- 4. Why shouldn't you use a standard identifier as the name of a memory cell in a program? Can you use a reserved word instead?

## 2.2 Variable Declarations and Data Types

## Variable Declarations

variable a name associated with a memory cell whose value can change
variable declarations statements that communicate to the compiler the characteristics of variables in the program and the kind of information stored in each variable

The memory cells used for storing a program's input data and its computational results are called **variables** because the values stored in variables can change (and usually do) as the program executes. The **variable declarations** in a C program communicate to the C compiler the names of all variables used in a program. They also tell the compiler what kind of information will be stored in each variable and how that information will be represented in memory. The variable

```
double miles; /* input - distance in miles. */
double kms; /* output - distance in kilometers */
```

give the names of two variables (miles, kms) used to store real numbers. Note that C ignores the comments on the right of each line describing the usage of each variable.
A variable declaration begins with an identifier (for example, **double**) that tells the C compiler the type of data (such as a real number) stored in a particular variable. You can declare variables for any data type. C requires you to declare every variable used in a program.
