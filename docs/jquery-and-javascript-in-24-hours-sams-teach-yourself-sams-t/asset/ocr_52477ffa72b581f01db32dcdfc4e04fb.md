The Animal class in Listing 18.5 illustrates this technique with a bare-bones implementation of these classes.

# LISTING 18.5 The Full Text of Animal.cpp

```
1: #include <iostream>
2:
3: enum COLOR { Red, Green, Blue, Yellow, White, Black, Brown } ;
4:
5: class Animal // common base to both horse and bird
6: {
7: public:
8: Animal(int);
9: virtual ~Animal() { std::cout << "Animal destructor ...\n"; }
10: virtual int getAge() const { return age; }
11: virtual void setAge(int newAge) { age = newAge; }
12: virtual void sleep() const = 0;
13: virtual void eat() const = 0;
14: virtual void reproduce() const = 0;
15: virtual void move() const = 0;
16: virtual void speak() const = 0;
17: private:
18: int age;
19: };
20:
21: Animal::Animal(int newAge):
22: age(newAge)
23: {
24: std::cout << "Animal constructor ...\n";
25: }
26:
27: class Mammal : public Animal
28: {
29: public:
30: Mammal(int newAge):Animal(newAge)
31: { std::cout << "Mammal constructor ...\n"; }
32: virtual ~Mammal() { std::cout << "Mammal destructor ...\n"; }
33: virtual void reproduce() const
34: { std::cout << "Mammal reproduction depicted ...\n"; }
35: };
36:
37: class Fish : public Animal
38: {
39: public:
40: Fish(int newAge):Animal(newAge)
41: { std::cout << "Fish constructor ...\n"; }
```