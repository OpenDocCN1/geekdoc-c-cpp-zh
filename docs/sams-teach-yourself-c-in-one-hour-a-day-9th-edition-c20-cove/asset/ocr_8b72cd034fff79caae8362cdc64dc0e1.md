freshwater one or a saltwater one, as shown in Listing 10.3.

# Input

# Listing 10.3 A Derived Class Constructor with Initialization Lists

```
0: #include <iostream>
1: using namespace std;
2:
3: class Fish
4: {
5: protected:
6: bool isFreshWaterFish; // accessible only to derived classes
7:
8: public:
9: // Fish constructor
10: Fish(bool isFreshWater) : isFreshWaterFish(isFreshWater) {}
11:
12: void Swim()
13: {
14: if (isFreshWaterFish)
15: cout << "Swims in lake" << endl;
16: else
17: cout << "Swims in sea" << endl;
18: }
19: };
20:
21: class Tuna: public Fish
22: {
23: public:
24: Tuna(): Fish(false) () // constructor initializes base
25: };
26:
27: class Carp: public Fish
28: {
29: public:
30: Carp(): Fish(true) {}
31: };
32:
33: int main()
34: {
35: Carp myLunch;
36: Tuna myDinner;
37:
38: cout << "About my food" << endl;
39:
```