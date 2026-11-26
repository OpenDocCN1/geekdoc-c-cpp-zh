# Input

# Listing 9.4 A Human Class with Multiple Constructors

```
0: #include <iostream>
1: #include <string>
2: using namespace std;
3: 
4: class Human
5: {
6: private:
7: string name;
8: int age;
9: 
10: public:
11: Human() // default constructor
12: {
13: age = 0; // initialized to ensure no junk value
14: cout << "Default constructor: name and age not set" << endl;
15: }
16: 
17: Human(string humansName, int humansAge) // overloaded
18: {
19: name = humansName;
20: age = humansAge;
21: cout << "Overloaded constructor creates ";
22: cout << name << " of " << age << " years" << endl;
23: }
24: };
25: 
26: int main()
27: {
28: Human firstMan; // use default constructor
29: Human firstWoman("Eve", 20); // use overloaded constructor
30: }
```

# Output

Default constructor: name and age not set
Overloaded constructor creates Eve of 20 years

# Analysis

main() in Lines 26 through 30 is minimalistic and creates two instances of the class Human. firstMan uses the default constructor, and firstWoman uses the overloaded constructor, which supplies the name and age at instantiation. The output is the result of object