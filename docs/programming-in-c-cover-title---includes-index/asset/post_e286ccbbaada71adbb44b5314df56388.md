
## Test Yourself

- 1. Fill in the blanks in each of the following:
- a. A string literal constant of zero length is called _______.
- b. Every string literal in C is terminated by _______.
- c. The amount of memory taken by an empty string literal is _______.
- d. The type of string literal is _______.
- e. A string literal constant is always enclosed within _______.
- f. Adjacent string literals are _______.
- g. The `scanf` function uses _______ format specification to read a string from the user.
- h. The _______ string library function is used to compare two strings without case sensitivity.
- i. The _______ character is used to invert a search set.
- j. The _______ function is used to read a character from the keyboard.
- k. Inputs to function `main` are given by making use of special arguments known as _______.

- 2. State whether each of the following is true or false. If false, explain why.
- a. The length of a string literal constant is equal to the number of characters present in it.
- b. The length of an empty string literal constant is one.
- c. The amount of the memory space required for storing a string literal constant is not fixed and depends upon the number of characters present in the string literal.
- d. The number of bytes required to store a string literal is equal to the number of characters present in it.
- e. It is not mandatory to use ampersand (i.e. address-of operator) with string variable names while reading string using the `scanf` function.
- f. Unlike the `scanf` function, the `gets` function reads the entire line of text until a new line character is encountered and does not stop upon encountering any other white-space character.
- g. The `printf` function can print a string on the screen without using any format specifier.
- h. If the character array to be printed does not have a terminating null character, the output would be the content of the character array followed by some garbage character.
- i. It is not mandatory to have the first argument of the `printf` function to be of `const char*` type.
- j. The string library function `strrev` reverses all the characters of a string including the null character.
- k. It is not possible to initialize a character array with a string literal constant.
- l. A list of strings can be stored by using a two-dimensional character array.

- 3. Programming exercises:
- a. A certain piece of text is entered. By mistake, at some places two or more spaces are placed between two words. Write a C program that removes these extra spaces between the words.
- b. Without using inbuilt string library functions, write a C program to check whether a given string is a palindrome or not.
- c. Write a C program to find the longest word in a given string. Also print the length of the word.
- d. Write a C program to read a text and omit all occurrences of a particular word in the text.
- e. Write a C program to read a text and omit all occurrences of a particular string in the text.
- f. Write a C program to read a text. Implement the find and replace functionality. The find functionality will find a given substring in the text, and the replace function will replace the found substring with a given string.

## SCOPE, LINKAGE, LIFETIME AND STORAGE CLASSES

### Learning Objectives

In this chapter, you will learn about:

- Scope and visibility of an identifier
- Local variables and global variables
- Linkage
- Different types of linkages in C
- The lifetime of an object
- Different storage classes
- How to allocate memory at the run time

### 7.1 Introduction

In the previous chapters, we have learnt about how to declare variables within a function and have seen that the amount of memory allocated to a variable depends upon its data type. We have restricted our discussion to the declaration of variables within a function (i.e. local variables) and have not discussed about the global variables (i.e. variables declared outside all the function definitions). The issues like scope, visibility, storage class and linkage of a variable were not included in the discussion. In this chapter, we will discuss these key issues in detail.

### 7.2 Scope

The scope of an identifier is a region of the program within which the identifier is visible (i.e. it can be used). In C language, the following four types of scopes are defined, which determine the visibility of an identifier:

- 1. File scope or global scope
- 2. Block scope or local scope
- 3. Function prototype scope
- 4. Function scope

#### 7.2.1 Determination of Scope of an Identifier

The scope of an identifier (except label) is determined by the position of its declaration. The scope of a label is determined by the position of its appearance. The rules to determine the scope of an identifier are as follows:

- 1. If a declaration statement that declares an identifier (except label) appears outside all the functions and their parameter lists, the identifier has file scope or global scope. Such a declaration statement is called global declaration, and the identifier is said to be global or external identifier.
- 2. If a declaration statement that declares an identifier (except label) appears inside a block (i.e. within an opening brace and its associated closing brace) or within a list of parameter declarations in a function definition, the identifier has block scope or local scope. Such a declaration is known as local declaration and the identifier is said to be local to the block in which it is declared, or local to the function if it appears within the list of parameter declarations in a function definition.
- 3. If a declaration statement that declares an identifier (except label) is a part of a list of parameter declarations in a function prototype, the identifier has function prototype scope.
- 4. A label is the only kind of identifier that always has function scope. It can be used anywhere within the function in which an identifier-labeled statement specifying the label name appears.

Consider the piece of code in Program 7-1 that makes the use of various identifiers. Based upon the position of their declarations, the scopes of the identifiers have been determined and are specified in column 3.

| Line | Prog 7-1.c (Column 2) | Scopes (Column 3) | Output window |
|---|---|---|---|
| 1 | //Identifiers and their scopes | | Enter two numbers 12 18 |
| 2 | #include<stdio.h> | | Sum is 25 |
| 3 | int sum_diff(int a, int b); | //← a and b have function prototype scope | Diff is -1 |
| 4 | int diff; | //← diff has file scope or global scope | Remarks: |
| 5 | main() | | • Since the declarations |
| 6 | { | | of the identifiers a and |
| 7 | int no1,no2,sum; | //←no1, no2 and sum have block scope or | b appear within the |
| 8 | printf("Enter two numbers \n"); | // local scope | function prototype, |
| 9 | scanf("%d %d",&no1,&no2); | // They are said to be local to the function | they have function |
| 10 | sum=sum_diff(no1,no2); | // main | prototype scope |
| 11 | printf("Sum is %d\n",sum); | | • The identifier diff |
| 12 | printf("Diff is %d\n",diff); | | appears outside the |
| 13 | } | | bodies of all the functions |
| 14 | int sum_diff(int f, int g) | //←f and g have block scope or local scope | and their parameter |
| 15 | { | // f and g are local to the function sum_diff | lists. Hence, it has file |
| 16 | int sum; | //←sum has block scope or local scope | or global scope |
| 17 | if(f>g) | // It is said to local to the function | • The identifiers no1,no2 |
| 18 | goto label; | // sum_diff | and sum appear within |
| 19 | else | | the definition of the |
| 20 | { | | function main, so they |
| 21 | sum=2*f; | | have local scope and |
| 22 | diff=0; | | are said to be local to |
| 23 | return sum; | | the function main |
| 24 | } | | • The identifiers f and g |
| 25 | label: | //←label has function scope | appear within the list |
| 26 | sum=f+g; | | of parameter declarations |
| 27 | diff=f-g; | | in the definition of |
| 28 | return sum; | | the function sum_diff, hence, they have local |
| 29 | } | | scope and are local to |
| | | | the function sum_diff |
| | | | • The identifier sum has |
| | | | local scope |
| | | | • The identifier label |
| | | | has function scope, since |
| | | | label names always |
| | | | have function scope |

Program 7-1 | A program that illustrates the concept of scope determination

#### 7.2.2 Termination of Scope of an Identifier

The termination of scope of an identifier is determined by the following rules:

- 1. File scope terminates with the end of the source file (commonly known as translation unit).
- 2. Block scope terminates with the end of the associated block (i.e. with the closing brace of the block).
