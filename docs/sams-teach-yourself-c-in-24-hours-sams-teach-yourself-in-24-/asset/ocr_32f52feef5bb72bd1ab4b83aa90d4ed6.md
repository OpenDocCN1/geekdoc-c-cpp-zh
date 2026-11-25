# LISTING 20.8 The Full Text of MemberPointer.cpp

```
1: #include <iostream>
2:
3: enum BOOL {FALSE, TRUE};
4:
5: class Mammal
6: {
7: public:
8: Mammal():age(1) { }
9: virtual ~Mammal() { }
10: virtual void speak() const = 0;
11: virtual void move() const = 0;
12: protected:
13: int age;
14: };
15:
16: class Dog : public Mammal
17: {
18: public:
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
40: Mammal * ptr = 0;
41: int animal;
42: int method;
43: bool fQuit = false;
44: while (fQuit == false)
45: {
46: std::cout << "(0) Quit (1) Dog (2) Cat (3) Horse: ";
47: std::cin >> animal;
48: switch (animal)
49: {
50: case 1:
51: ptr = new Dog;
52: break;
53: case 2:
54: ptr = new Cat;
55:
```