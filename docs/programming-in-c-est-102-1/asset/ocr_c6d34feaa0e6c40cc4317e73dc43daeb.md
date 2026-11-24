# 4.3.1.1 Defining a structure in C

Each member in the struct statement is a normal variable definition like int I; or float f; or some other valid variable definition and the struct tag is optional.

# Example 15: To declare the student structure

```
struct Student
{
 char name[25];
 int age;
 char branch[10];
 char gender;
};
```

Here struct Student declares a structure to hold the details of a student which consists of 4 data fields, namely name, age, branch and gender. These fields are called structure elements or members.

Each member can have different datatype, like in this case, name is an array of char type and age is of int type etc. Student is the name of the structure and is called as the structure tag.

# 4.3.1.2 Declaring Structure Variables

It is possible to declare variables of a structure, either along with structure definition or after the structure is defined. Structure variable declaration is similar to the declaration of any normal variable of any other datatype. Structure variables can be declared in following two ways:

+   1) Declaring Structure variables separately

```
struct Student
{
 char name[25];
 int age;
 char branch[10];
 char gender;
};
struct Student S1, S2; //declaring variables of struct Student
```

+   2) Declaring Structure variables with structure definition

```
struct Student
{
```