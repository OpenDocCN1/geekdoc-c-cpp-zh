On line 12, 7 is assigned to rSomeRef. Because this is a reference, it is an alias for intOne, and therefore the 7 is really assigned to intOne, as is shown by the display on lines 13 and 14.

> The reference operator & is the same symbol as the one used for the address of operator. In this case, it is used in the declaration.
> 
> Remember, with pointers, an asterisk (*) in the declaration means that the variable is a pointer. When used in a statement, it is the indirection operator when used with pointers or the multiplication operator when used in a mathematical expression.

# Using the Address of Operator on References

If you ask a reference for its address, it returns the address of its target. That is the nature of references—they are aliases for the target.

The Reference2 program in Listing 12.2 demonstrates this concept.

```
LISTING 12.2 The Full Text of Reference2.cpp
1: #include <iostream>
2:
3: int main()
4: {
5: int intOne;
6: int &rSomeRef = intOne;
7:
8:
9: intOne = 5;
10: std::cout << "intOne: " << intOne << "\n";
11: std::cout << "rSomeRef: " << rSomeRef << "\n";
12:
13: std::cout << "&intOne: " << &intOne << "\n";
14: std::cout << "&rSomeRef: " << &rSomeRef << "\n";
15:
16: return 0;
17: }
```

Here's the output for the Reference2 program:

```
intOne: 5
rSomeRef: 5
&intOne: 0xbff012ff7c
&rSomeRef: 0xbff012ff7c
```

Once again, rSomeRef is initialized as a reference to intOne. This time the addresses of the two variables are displayed and they are identical. C++ gives you no way to