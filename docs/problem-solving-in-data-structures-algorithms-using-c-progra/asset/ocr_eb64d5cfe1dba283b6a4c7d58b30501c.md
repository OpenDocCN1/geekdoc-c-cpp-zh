# Dictionary / Symbol Table

A symbol table is a mapping between a string ( key) and a value that can be of any type. A value can be an integer such as occurrence count, dictionary meaning of a word and so on.

# Binary Search Tree (BST) for Strings

Binary Search Tree (BST) is the simplest way to implement symbol table. Simple strcmp() function can be used to compare two strings. If all the keys are random, and the tree is balanced. Then on an average key lookup can be done in O(logn) time.

![](bbox=[0.15, 0.37, 0.85, 0.53])

BINARY SEARCH TREE AS DICTIONARY

Below is an implementation of binary search tree to store string as key. This will keep track of the occurrence count of words in a text.

# Example 14.6:

```
1. #include<stdio.h>
2. #include<stdlib.h>
3. #include<string.h>
4. #include<iostream>
5. using namespace std;
6.
7. struct treeNode_t{
8.     char* value;
```