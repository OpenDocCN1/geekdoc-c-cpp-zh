element (positioned at index 0) as the starting point and then skips N elements by adding the offset computed as *N*sizeof(element) to reach the address containing the (N + 1)th element. The C++ compiler does not check if the index is within the defined bounds of the array. You can try fetching the element at index 1001 in an array of only 10 elements, but by doing so, you put the security and stability of your program at risk. The onus of ensuring that an array is not accessed beyond its bounds lies solely on the programmer.

# Caution

> Accessing an array beyond its bounds results in unpredictable behavior. In many cases, this causes the program to crash. Accessing arrays beyond their bounds should be avoided at all costs.

Listing 4.1 demonstrates how you declare an array of integers, initialize its elements to integer values, and access them to display them onscreen.

# Input

# Listing 4.1 Declaring an Array of Integers and Accessing Its Elements

```
0: #include <iostream>
1:
2: using namespace std;
3:
4: int main ()
5: {
6:   int myNumbers[5] = {34, 56, -21, 5002, 365};
7:
8:   cout << "First element at index 0: " << myNumbers [0] << endl;
9:   cout << "Second element at index 1: " << myNumbers [1] << endl;
10: cout << "Third element at index 2: " << myNumbers [2] << endl;
11: cout << "Fourth element at index 3: " << myNumbers [3] << endl;
12: cout << "Fifth element at index 4: " << myNumbers [4] << endl;
13:
14:   return 0;
15: }
```

# Output

First element at index 0: 34
Second element at index 1: 56
Third element at index 2: -21
Fourth element at index 3: 5002
Fifth element at index 4: 365