On lines 35 and 36, the pointers are assigned their return values. On line 37, value is assigned a success value of 0. On line 39, value is returned.

One improvement to this program might be to declare the following:

```
enum ERR_CODE { SUCCESS, ERROR };
```

Then, rather than returning 0 or 1, the program could return SUCCESS or ERROR. Enumerated constants are given integer values based on their order unless otherwise specified, so the first enumerated value (SUCCESS) is given the value 0 and the second is given the value 1.

# Returning Values by Reference

Although the ReturnPointer program works, it can be made easier to read and maintain by using references rather than pointers. The ReturnReference program in Listing 12.8 shows the same program rewritten to use references and to incorporate the ERR_CODE enumeration.

# LISTING 12.8 The Full Text of ReturnReference.cpp

```
1: #include <iostream>
2:
3: enum ERR_CODE { SUCCESS, ERROR };
4:
5: enum ERR_CODE factor(int, int&, int&);
6:
7: int main()
8: {
9:     int number, squared, cubed;
10:    ERR_CODE result;
11:
12:    std::cout << "Enter a number (0 - 20): ";
13:    std::cin >> number;
14:
15:    result = factor(number, squared, cubed);
16:
17:    if (result == SUCCESS)
18:    {
19:        std::cout << "\nnumber: " << number << "\n";
20:        std::cout << "squared: " << squared << "\n";
21:        std::cout << "cubed: " << cubed << "\n";
22:    }
23:    else
24:    {
25:        std::cout << "Error encountered!\n";
26:    }
27:
28:    return 0;
29: }
30:
31: ERR_CODE factor(int n, int &rSquared, int &rCubed)
32: {   if (n > 20)
```