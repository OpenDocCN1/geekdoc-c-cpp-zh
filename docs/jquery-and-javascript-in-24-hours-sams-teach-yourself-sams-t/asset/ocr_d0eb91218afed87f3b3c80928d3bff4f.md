![](bbox=[0.1, 0.12, 0.88, 0.46])

Different computers number the memory using different complex schemes. Usually, programmers don't need to know the particular address of any given variable because the compiler handles the details. If you want this information, you can use the address-of operator &, which is demonstrated in the Addresser program in Listing 10.1.

# LISTING 10.1 The Full Text of Addresser.cpp

```
1: #include <iostream>
2:
3: int main()
4: {
5:    unsigned short shortVar = 5;
6:    unsigned long longVar = 65535;
7:    long sVar = -65535;
8:
9:    std::cout << "shortVar:\t" << shortVar;
10:   std::cout << "\tAddress of shortVar:\t" << &shortVar << " \n";
11:   std::cout << "longVar:\t" << longVar;
12:   std::cout << "\tAddress of longVar:\t" << &longVar << " \n";
13:   std::cout << "sVar:\t\t" << sVar;
14:   std::cout << "\tAddress of sVar:\t" << &sVar << " \n";
15:   std::cout << "longVar:\t" << &sVar << " \n";
16:   return 0;
17: }
```