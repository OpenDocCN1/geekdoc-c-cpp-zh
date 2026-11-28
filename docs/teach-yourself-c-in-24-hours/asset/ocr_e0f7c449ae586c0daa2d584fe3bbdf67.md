# FIGURE 10.1 A schematic representation of theAge.

![](bbox=[0.23, 0.14, 0.82, 0.37])

the compiler handles the details. If you want this information, you can use the address of operator &, which is illustrated in the Addresser program in Listing 10.1.

# LISTING 10.1 The Full Text of Addresser.cpp

```
1: #include <iostream>
2:
3: int main()
4: {
5: unsigned short shortVar = 5;
6: unsigned long longVar = 65535;
7: long sVar = -65535;
8:
9: std::cout << "shortVar:\t" << shortVar;
10: std::cout << "\tAddress of shortVar:\t" << &shortVar << "\n";
11: std::cout << "longVar:\t" << longVar;
12: std::cout << "\tAddress of longVar:\t" << &longVar << "\n";
13: std::cout << "sVar:\t" << sVar;
14: std::cout << "\tAddress of sVar:\t" << &sVar << "\n";
15:
16: return 0;
17: }
```

Addresser produces output such as the following:

```
shortVar: 5 Address of shortVar: 0x8fc9:fff4
longVar: 65535 Address of longVar: 0x8fc9:fff2
sVar: -65535 Address of sVar: 0x8fc9:ffee
```

The actual address of each pointer will differ because each computer will store variables at different addresses, depending on what else is in memory and how much memory is available.