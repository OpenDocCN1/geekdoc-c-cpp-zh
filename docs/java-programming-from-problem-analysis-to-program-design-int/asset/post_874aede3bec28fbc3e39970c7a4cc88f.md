
Now let's consider the statement:

```
System.out.println("7 + 8 = " + (7 + 8));
```

In this output statement, the parentheses contain the string "7 + 8 = ", + (the plus sign), and the expression (7 + 8). In the expression (7 + 8), notice the parentheses around 7 + 8. This causes the system to add the numbers 7 and 8, resulting in 15. The number 15 is then converted to the string "15" and then joined with the string "7 + 8 = ". Therefore, the output of this statement is:

7 + 8 = 15

In this and the next chapter, until we explain how to construct a Java program properly, we will use output statements such as the preceding ones to explain concepts.

Before closing this section, let's look at some other features of the preceding Java program. The basic unit of a Java program is a class. Typically, every Java class consists of one or more methods. Roughly speaking, a method is a sequence of statements or instructions whose objective is to accomplish something. The first line of the program is:

```
public class ASimpleJavaProgram
```

ASimpleJavaProgram is the name of the Java class. The second line of the program consists of the left brace, which is matched with the second right brace (the very last brace). These braces together mark the beginning of and end of (the body of) the class ASimpleJavaProgram. The third line consists of:

```
public static void main(String[] args)
```

This is the heading of the method named main. A Java class can have at most one method main. If a Java class contains an application program, such as the preceding program, it must contain the method main. When you execute (run) a Java (application) program, execution always begins with the method main.

The eighth line consists of a left brace (the second left brace of the program). This marks the beginning of (the body of) the method main. The first right brace (on the 12th line of the program) matches this left brace and marks the end of (the body of) the method main. The method main is indented to set it apart.

In the next section, you will learn about the purpose of the lines shown in green in the program.

## Basics of a Java Program

As we stated in the previous chapter, the two types of Java programs are Java applets and Java application programs. Java applets are programs designed to run on a Web browser. Java application programs do not require a Web browser. To introduce the basic Java components, in the next few chapters we develop Java application programs. Java applets are considered later.

If you have never seen a program written in a programming language, the Java program, ASimpleJavaProgram, given in the previous section, may seem to be written in a foreign language. To make meaningful sentences in any foreign language, you must learn its alphabet, words, and grammar. The same is true of a programming language. To write meaningful programs, you must learn the programming language’s special symbols, words, and syntax rules. The syntax rules tell you which statements (instructions) are legal, or accepted by the programming language, and which are not. You must also learn the semantic rules, which determine the meaning of the instructions. The programming language’s rules, symbols, special words, and their meanings enable you to write programs to solve problems.

Programming language: A set of rules, symbols, and special words used to construct programs.

In the remainder of this section, you will learn about some of the special symbols used in a Java program. Additional symbols are introduced as other concepts are encountered in later chapters. Similarly, syntax and semantic rules are introduced and discussed throughout the book.

## Comments

The program that you write should be clear not only to you, but also to the reader of your program. Part of good programming is the inclusion of comments in the program. Typically, comments can be used to identify the authors of the program, give the date when the program is written or modified, give a brief explanation of the program, and explain the meaning of key statements in a program. In the programming examples, for the programs that we write, we will not include the date when the program is written, consistent with the standard convention for writing such books.

Comments are for the reader, not for the compiler. So when a compiler compiles a program to check for the syntax errors, it completely ignores comments. Throughout this book, comments are shown in green.

ASimpleJavaProgram, given in the previous section, contains the following comments:

```
//**********************************************************
// This is a simple Java program. It displays three lines
// of text, including the sum of two numbers.
//**********************************************************
```

A Java program has two common types of comments—single-line comments and multiple-line comments.

### Single-line comments

begin with // and can be placed anywhere in the line. Everything encountered in that line after // is ignored by the compiler. For example, consider the following statement:

```
System.out.println("7 + 8 = " + (7 + 8));
```

You can put comments at the end of this line as follows:

```
System.out.println("7 + 8 = " + (7 + 8)); //prints: 7 + 8 = 15
```

This comment could be meaningful for a beginning programmer.

Multiple-line comments are enclosed between /* and */. The compiler ignores anything that appears between /* and */. For example, the following is an example of a multiple-line comment:

```
/*
You can include comments that can
occupy several lines.
*/
```

## Special Symbols

The following are some of the special symbols:

```
+ - * /
. ; ? ,
<= ! == >=
```

The first row includes mathematical symbols for addition, subtraction, multiplication, and division. The second row consists of punctuation marks taken from English grammar. Note that the comma is a special symbol. In Java, commas are used to separate items in a list. Semicolons are used to end a Java statement. The third row contains symbols used for comparisons. Note that a blank, which is not shown above, is also a special symbol. You create a blank symbol by pressing the spacebar (only once) on the keyboard. The third row consists of tokens made up of two characters, but which are regarded as single symbols. No character can come between the two characters in these symbols, not even a blank.

## Reserved Words (Keywords)

A second category of tokens is reserved words. Some reserved words include the following:

```
int, float, double, char, void, public, static, throws, return
```

Reserved words are also called keywords. The letters in a reserved word are always lowercase. Like the special symbols, each reserved word is considered a single symbol. Furthermore, reserved words cannot be redefined within any program; that is, they cannot be used for anything other than their intended use. For a complete list of reserved words in Java, see Appendix A.

NOTE Throughout this book, the reserved words are shown in blue.

## Identifiers

A third category of tokens is identifiers. Identifiers are names of things, such as variables, constants, and methods, that appear in programs. Some identifiers are predefined; others are defined by the user. All identifiers must obey Java’s rules for identifiers.

Identifier: A Java identifier consists of letters, digits, the underscore character (_), and the dollar sign ($) and must begin with a letter, underscore, or the dollar sign.

Identifiers can be made of only letters, digits, the underscore character (_), and the dollar sign ($); no other symbols are permitted to form an identifier.

Java is case sensitive—uppercase and lowercase letters are considered different. Thus, the identifier NUMBER is not the same as the identifier number or the identifier Number. Similarly, the identifiers X and x are different.

In Java, identifiers can be any length. Some predefined identifiers that you will encounter frequently are print, println, and printf, which are used when generating output, and nextInt, nextDouble, next, and nextLine, which are used to input data. Unlike reserved words, predefined identifiers can be redefined, but it would be unwise to do so.

### EXAMPLE 2-1

The following are legal identifiers in Java:

```
first
conversion
payRate
counter1
$Amount
```

Table 2-1 shows some illegal identifiers and explains why they are illegal.

### TABLE 2-1 Examples of Illegal Identifiers

| Illegal identifier | Description |
|---|---|
| employee Salary | There can be no space between employee and Salary. |
| Hello! | The exclamation mark cannot be used in an identifier. |
| one+two | The symbol + cannot be used in an identifier. |
| 2nd | An identifier cannot begin with a digit. |
