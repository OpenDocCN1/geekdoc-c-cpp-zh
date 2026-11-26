```
class MyBuffer
{
// ... other class members
public:
/*const*/ char& operator [] (int index) /*const*/
{
// return the char at position index in buffer
}
};
```

Listing 12.10 demonstrates how the subscript operator ([]) helps a user iterate through the characters contained in an instance of MyBuffer using normal array semantics.

# Input

# Listing 12.10 Implementing a Subscript Operator ([]) in the MyBuffer Class to Allow Random Access to Characters Contained in MyBuffer::myNums

```
0: #include <iostream>
1: using namespace std;
2:
3: class MyBuffer
4: {
5: private:
6: int* myNums;
7: unsigned int buflength;
8:
9: public:
10: MyBuffer(unsigned int length)
11: {
12: buflength = length;
13: myNums = new int[length]; // allocate memory
14: }
15:
16: int& operator[] (unsigned int index)
17: {
18: return myNums[index];
19: }
20:
21: // Insert copy constructor & copy assignment operator
22: // from previous listings here
23:
24: ~MyBuffer()
25: {
26: delete[] myNums; // free allocated memory
27: }
```