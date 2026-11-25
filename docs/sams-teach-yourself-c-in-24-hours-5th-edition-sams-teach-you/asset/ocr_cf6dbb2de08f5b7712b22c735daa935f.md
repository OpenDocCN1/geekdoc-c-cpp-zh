# LISTING 13.2 The Full Text of ConstPasser.cpp

```
1: #include <iostream>
2:
3: class SimpleCat
4: {
5:   public:
6:     SimpleCat();
7:     SimpleCat(SimpleCat&);
8:     ~SimpleCat();
9:
10:    int GetAge() const { return itsAge; }
11:    void SetAge(int age) { itsAge = age; }
12:
13:   private:
14:     int itsAge;
15: };
16:
17: SimpleCat::SimpleCat()
18: {
19:   std::cout << "Simple Cat Constructor ...\n";
20:   itsAge = 1;
21: }
22:
23: SimpleCat::SimpleCat(SimpleCat&)
24: {
25:   std::cout << "Simple Cat Copy Constructor ...\n";
26: }
27:
28: SimpleCat::~SimpleCat()
29: {
30:   std::cout << "Simple Cat Destructor ...\n";
31: }
32:
33: const SimpleCat * const
34: FunctionTwo (const SimpleCat *const theCat);
35:
36: int main()
37: {
38:   std::cout << "Making a cat ...\n";
39:   SimpleCat Frisky;
40:   std::cout << "Frisky is ";
41:   std::cout << Frisky.GetAge() << " years old\n";
42:   int age = 5;
43:   Frisky.SetAge(age);
44:   std::cout << "Frisky is ";
45:   std::cout << Frisky.GetAge() << " years old\n";
46:   std::cout << "Calling FunctionTwo ...\n";
47:   FunctionTwo(&Frisky);
48:   std::cout << "Frisky is ";
49:   std::cout << Frisky.GetAge() << " years old\n";
50:   return 0;
51: }
52: // functionTwo, passes a const pointer
53: const SimpleCat * const
54: FunctionTwo (const SimpleCat * const theCat)
```