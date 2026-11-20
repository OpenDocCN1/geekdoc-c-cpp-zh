# LISTING 10.2 The Full Text of Pointer.cpp

```
1: #include <iostream>
2: 
3: int main()
4: {
5:    int myAge;      // a variable
6:   int *pAge = nullptr; // a pointer
7: 
8:   myAge = 5;
9:   pAge = &myAge;  // assign address of myAge to pAge
10:  std::cout << "myAge: " << myAge << "\n";
11:  std::cout << "*pAge: " << *pAge << "\n\n";
12: 
13:  std::cout << "*pAge = 7\n";
14:  *pAge = 7;      // sets myAge to 7
15:  std::cout << "*pAge: " << *pAge << "\n";
16:  std::cout << "myAge: " << myAge << "\n\n";
17: 
18:  std::cout << "myAge = 9\n";
19:  myAge = 9;
20:  std::cout << "*pAge: " << *pAge << "\n";
21:  std::cout << "myAge: " << myAge << "\n\n";
22: 
23:  return 0;
24: }
```

Because the program uses nullptr, a recent addition to the C++ language, it must be compiled with the flag --std=c++14. Here's this program's output:

```
myAge: 5
*pAge: 5
*pAge = 7
*pAge: 7
myAge: 7
myAge: 9
*pAge: 9
```

This program declares two variables: an int myAge and a pointer pAge, which is a pointer to an int and holds the address of myAge. myAge is assigned the value 5 in line 8; this is verified by the output.

In line 9, pAge is assigned the address of myAge. In line 11, pAge is dereferenced and displayed, showing that the value at the address that pAge stores is the 5 stored in myAge. In line 14, the