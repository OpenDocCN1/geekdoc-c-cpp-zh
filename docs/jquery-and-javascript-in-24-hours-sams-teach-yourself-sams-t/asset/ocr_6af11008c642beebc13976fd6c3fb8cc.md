book all reference names are prefixed with r and the second letter is capitalized. So, if you have an integer variable named someInt, you can make a reference to that variable with the following statement:

```
int &rSomeRef = someInt;
```

This is read as “rSomeRef is a reference to an integer that is initialized to refer to someInt.” The Reference program in Listing 12.1 shows how references are created and used.

# LISTING 12.1 The Full Text of Reference.cpp

```
1: #include <iostream>
2:
3: int main()
4: {
5:   int intOne;
6:   int &rSomeRef = intOne;
7:
8:   intOne = 5;
9:   std::cout << "intOne: " << intOne << std::endl;
10: std::cout << "rSomeRef: " << rSomeRef << std::endl;
11:
12: rSomeRef = 7;
13: std::cout << "intOne: " << intOne << std::endl;
14: std::cout << "rSomeRef: " << rSomeRef << std::endl;
15:
16: return 0;
}
```

Reference produces the following output:

```
intOne: 5
rSomeRef: 5
intOne: 7
rSomeRef: 7
```

On line 5, a local int variable, intOne, is declared. On line 6, a reference to an int, rSomeRef, is declared and initialized to refer to intOne. If you declare a reference but don’t initialize it, you get a compiler error. References must be initialized.

On line 8, intOne is assigned the value 5. On lines 9-10, the values in intOne and rSomeRef are displayed, and are the same because rSomeRef is simply the reference to intOne.

On line 12, 7 is assigned to rSomeRef. Because this is a reference, it is an alias for intOne, and therefore the 7 is really assigned to intOne, as is shown by the display on lines 13-14.