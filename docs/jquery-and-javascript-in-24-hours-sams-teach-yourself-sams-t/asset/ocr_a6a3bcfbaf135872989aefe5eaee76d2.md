```
19: void speak() const { std::cout << "Woof!\n"; }
20: void move() const { std::cout << "Walking to heel ...\n"; }
21: };
22:
23: class Cat : public Mammal
24: {
25: public:
26: void speak() const { std::cout << "Meow!\n"; }
27: void move() const { std::cout << "Slinking ...\n"; }
28: };
29:
30: class Horse : public Mammal
31: {
32: public:
33: void speak() const { std::cout << "Winnie!\n"; }
34: void move() const { std::cout << "Galloping ...\n"; }
35: };
36:
37: int main()
38: {
39: void (Mammal::*pFunc)() const = 0;
40: Mammal* ptr = 0;
41: int animal;
42: int method;
43: bool fQuit = false;
44:
45: while (fQuit == false)
46: {
47: std::cout << "(0) Quit (1) Dog (2) Cat (3) Horse: ";
48: std::cin >> animal;
49: switch (animal)
50: {
51: case 1:
52: ptr = new Dog;
53: break;
54: case 2:
55: ptr = new Cat;
56: break;
57: case 3:
58: ptr = new Horse;
59: break;
60: default:
61: fQuit = true;
62: break;
63: }
64: if (fQuit)
65: break;
```