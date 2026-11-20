```
8: ~SimpleCat();
9: int GetAge() const { return itsAge; }
10: void SetAge(int age) { itsAge = age; }
11: 
12: private:
13: int itsAge;
14: };
15: 
16: SimpleCat::SimpleCat()
17: {
18: std::cout << "Simple Cat Constructor ..." << std::endl;
19: itsAge = 1;
20: }
21: 
22: SimpleCat::SimpleCat(SimpleCat&)
23: {
24: std::cout << "Simple Cat Copy Constructor ..." << std::endl;
25: }
26: 
27: SimpleCat::~SimpleCat()
28: {
29: std::cout << "Simple Cat Destructor ..." << std::endl;
30: }
31: 
32: const SimpleCat * const
33: FunctionTwo (const SimpleCat * const theCat);
34: 
35: int main()
36: {
37: std::cout << "Making a cat ..." << std::endl;
38: SimpleCat Frisky;
39: std::cout << "Frisky is ";
40: std::cout << Frisky.GetAge() << " years old" << std::endl;
41: int age = 5;
42: Frisky.SetAge(age);
43: std::cout << "Frisky is ";
44: std::cout << Frisky.GetAge() << " years old" << std::endl;
45: std::cout << "Calling FunctionTwo ..." << std::endl;
46: FunctionTwo(&Frisky);
47: std::cout << "Frisky is ";
48: std::cout << Frisky.GetAge() << " years old" << std::endl;
49: return 0;
50: }
51: 
52: // functionTwo, passes a const pointer
53: const SimpleCat * const
54: FunctionTwo (const SimpleCat * const theCat)
```