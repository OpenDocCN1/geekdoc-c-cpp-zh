# Chapter 22 New Features of C++

# 22.1 Introduction

The ANSI/ISO committee has added new features like new data types, new-style casts, new keywords, keywords for operators, the concept of namespaces, new header files as part of the specifications of C++. The features are intended mainly to improve the degree of readability of programs and the level of convenience offered to the programmers.
We will now get to know the significance of these in the following sections.

# 22.2 New Data Types

The ANSI C++ standard now has added two more new data types namely bool and wchar_t to the already rich set of data types of C++.

The bool data type can store either true or false value. The numerical value of true is 1 and that of false is 0.

```
bool v1, v2, v3, v4;
```

v1, v2, v3 and v4 are declared to be variables of bool type.

```
v1 = true;
v2 = false;
```

are valid statements.

```
v3 = 3 > 5;
```

Here v3 would get the value 0.

```
v4 = 5 > 4;
```

Here v4 would get the value 1.

Note that true and false are now the keywords of C++.