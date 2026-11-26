# Listing 10.6 Using Tuna ::Swim() to Hide the Overloaded Method Fish ::Swim(bool)

```
0: #include <iostream>
1: using namespace std;
2:
3: class Fish
4: {
5: public:
6: void Swim()
7: {
8: cout << "Fish swims... !" << endl;
9: }
10: void Swim(bool isFreshWaterFish) // overloaded version
11: {
12: if (isFreshWaterFish)
13: cout << "Swims in lake" << endl;
14: else
15: cout << "Swims in sea" << endl;
16: }
17: class Tuna: public Fish
18: {
19: public:
20: void Swim()
21: {
22: cout << "Tuna swims real fast" << endl;
23: }
24: int main()
25: {
26: Tuna myDinner;
27: cout << "About my food" << endl;
28: // myDinner.Swim(false); //failure: Tuna::Swim() hides Fish::Swim(b
29: myDinner.Swim();
30: return 0;
31: }
```

# Output