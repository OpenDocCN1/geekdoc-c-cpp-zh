```
0: #include <bitset>
1: #include <iostream>
2: #include <string>
3:
4: int main()
5: {
6:     using namespace std;
7:
8:     bitset<4> fourBits; // 4 bits initialized to 0000
9:     cout << "Initial contents of fourBits: " << fourBits << endl;
10:
11:    bitset<5> fiveBits("10101"); // 5 bits 10101
12:    cout << "Initial contents of fiveBits: " << fiveBits << endl;
13:
14:    bitset<6> sixBits(0b100001); // binary literal introduced in C++14
15:    cout << "Initial contents of sixBits: " << sixBits << endl;
16:
17:    bitset<8> eightBits(255); // 8 bits initialized to long int 255
18:    cout << "Initial contents of eightBits: " << eightBits << endl;
19:
20:    // instantiate one bitset as a copy of another
21:    bitset<8> eightBitsCopy(eightBits);
22:
23:    return 0;
24: }
```

# Output

Initial contents of fourBits: 0000
Initial contents of fiveBits: 10101
Initial contents of sixBits: 100001
Initial contents of eightBits: 11111111

# Analysis

This example demonstrates four different ways of constructing a bitset object. The default constructor initializes the bit sequence to 0 in Line 8. A string that contains the representation of the desired bit sequence is used in Line 11. Lines 14 and 17 demonstrate the use of a binary literal and an integer to initialize the bitset, while Line 21 demonstrates the use of the copy constructor in initializing from another bitset object. Note that in each of these instances, you have to supply the number of bits that the bitset is supposed to contain as a template parameter. This number is fixed at compile time; it isn't dynamic. You can't insert more bits into a bitset than you specified in your code; this is different from a vector, where you can insert more elements than the size planned at compile time.