# 11.1 Introduction

Pointer variables are also known as pointers. You can use a pointer to reference the address of an array, an object, or any variable.

Pointer is one of the most powerful features in C++. It is the heart and soul of the C++ programming language. Many of the C++ language features and libraries are built using pointers. To see why pointers are needed, let us consider writing a program that processes an unspecified number of integers. You would use an array to store the integers. But how do you create the array if you don't know its size? The size may change as you add or remove integers. To deal with this, your program needs the ability to allocate and release the memory for the integers on the fly at runtime. This can be accomplished using pointers.

# 11.2 Pointer Basics

A pointer variable holds the memory address. Through the pointer, you can use the dereference operator * to access the actual value at a specific memory location.

Pointer variables, simply called pointers, are declared to hold memory addresses as their values. Normally, a variable contains a data value—e.g., an integer, a floating-point value, and a character. However, a pointer contains the memory address of a variable that in turn contains a data value. As shown in Figure 11.1, pointer pCount contains the memory address for variable count. Each byte of memory has a unique address. A variable's address is the address of the first byte allocated to that variable. Suppose three variables count, status, and letter are declared as follows:

```
```
int count = 5;
short status = 2;
char letter = 'A';
string s("ABC");
```
```

As shown in Figure 11.1, variable count is declared as an int type which contains four bytes, variable status is declared as a short type which contains two bytes, and variable letter is declared as a char type which contains one byte. Note that the ASCII code for 'A' is hex 55. Variable s is declared as a string type whose memory size may change, depending on the number of the characters in the string, but the memory address for the string is fixed, once string is declared.

Like any other variables, pointers must be declared before they can be used. To declare a pointer, use the following syntax:

```
```
dataType* pVarName;
```
```

Each variable being declared as a pointer must be preceded by an asterisk (*). For example, the following statements declare pointers named pCount, pStatus, and pLetter, which can point to an int variable, a short variable, a char variable, and a string, respectively.

```
```
int* pCount;
short* pStatus;
char* pLetter;
string* pString;
```
```

You can now assign the address of a variable to a pointer. For example, the following code assigns the address of variable count to pCount:

```
```
pCount = &count;
```
```

The ampersand (&) symbol is called the address operator when placed in front of a variable. It is a unary operator that returns the variable's address. So, you may pronounce &count as the address of count.