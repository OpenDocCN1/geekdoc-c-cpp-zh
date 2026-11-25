access the address of the reference itself because it is not meaningful, as it would be if you were using a pointer or other variable. References are initialized when created and always act as a synonym for their target, even when the address of operator is applied.

For example, if you have a class called President, you might declare an instance of that class as follows:

```
President Barack_Obama;
```

You might then declare a reference to President and initialize it with this object:

```
President &Obama = Barack_Obama;
```

There is only one President; both identifiers refer to the same object of the same class. Any action you take on Obama will be taken on Barack_Obama, as well.

Be careful to distinguish between the & symbol on line 6 of Listing 12.2, which declares a reference to int named rSomeRef, and the & symbols on lines 12 and 13, which return the addresses of the integer variable intOne and the reference rSomeRef.

Normally, when you use a reference, you do not use the address of operator. You just use the reference as you would use the target variable. This is shown on line 10.

Even experienced C++ programmers, who know the rule that references cannot be reassigned and are always aliases for their target, can be confused by what happens when you try to reassign a reference: What appears to be a reassignment turns out to be the assignment of a new value to the target.

This is demonstrated by the Assignment program in Listing 12.3.

# LISTING 12.3 The Full Text of Assignment.cpp

```
1: #include <iostream>
2:
3: int main()
4: {
5:   int intOne;
6:   int &rSomeRef = intOne;
7:
8:   intOne = 5;
9:   std::cout << "intOne:" << intOne << "\n";
10:   std::cout << "rSomeRef:" << rSomeRef << "\n";
11:   std::cout << "&intOne:" << &intOne << "\n";
12:   std::cout << "&rSomeRef:" << &rSomeRef << "\n";
13:
14:   int intTwo = 8;
15:   rSomeRef = intTwo; // not what you think!
16:   std::cout << "intOne:" << intOne << "\n";
17:   std::cout << "intTwo:" << intTwo << "\n";
```