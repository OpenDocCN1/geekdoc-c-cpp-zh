example. Since C++17, such unnecessary copy steps are elided (that is, eliminated) by default.

See Listing 8.18 to understand how functions can use references instead of return values.

# Input

# Listing 8.18 Function That Calculates Square Returned in a Parameter by Reference

```
0: #include <iostream>
1: using namespace std;
2:
3: void Square(int& number)
4: {
5:     number *= number;
6: }
7:
8: int main()
9: {
10:    cout << "Enter a number you wish to square: ";
11:   int number = 0;
12:   cin >> number;
13:
14:   Square(number);
15:   cout << "Square is: " << number << endl;
16:
17:   return 0;
18: }
```

# Output

Enter a number you wish to square: 5
Square is: 25

# Analysis

The function that performs the operation of squaring is in Lines 3 through 6. Note how it accepts the number to be squared as a parameter by reference and returns the result. If you forgot to mark the parameter number as a reference (s), the result does not reach the calling function main() because Square() then performs its operations on a local copy of number, which is destroyed when the function exits. By using references, you ensure that Square() is operating in the same address space where number in main() is defined. Thus, the result of the operation is available in main() even after the function Square() has exited.

In this example, Square() modifies the number sent by the caller. If you need both values—the original and the square—you can have the function accept two parameters: one that