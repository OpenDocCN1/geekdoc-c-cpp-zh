The Mammal5 program (Listing 16.5) illustrates what happens if the Dog class overrides the speak( ) method in Mammal. To save room, the accessor functions have been left out of these classes.

# LISTING 16.5 The Full Text of Mammal5.cpp

```
1: #include <iostream>
2:
3: enum BREED { YORKIE, CAIRN, DANDIE, SHETLAND, DOBERMAN, LAB };
4:
5: class Mammal
6: {
7:   public:
8:     // constructors
9:     Mammal() { std::cout << "Mammal constructor ...\n"; }
10:    ~Mammal() { std::cout << "Mammal destructor ...\n"; }
11:
12:     // other methods
13:     void speak() const { std::cout << "Mammal sound!\n"; }
14:     void sleep() const { std::cout << "Shhh. I'm sleeping.\n"; }
15:
16:     protected:
17:       int age;
18:       int weight;
19:     };
20:
21: class Dog : public Mammal
22: {
23:   public:
24:     // constructors
25:     Dog() { std::cout << "Dog constructor ...\n"; }
26:    ~Dog() { std::cout << "Dog destructor ...\n"; }
27:
28:     // other methods
29:     void wagTail() { std::cout << "Tail wagging ...\n"; }
30:     void begForFood() { std::cout << "Begging for food...\n"; }
31:     void speak() const { std::cout << "Woof!\n"; }
32:
33:     private:
34:       BREED breed;
35:     };
36:
37: int main()
38: {
39:   Mammal bigAnimal;
40:   Dog fido;
41:   bigAnimal.speak();
42:   fido.speak();
43:   return 0;
44: }
```

Here's the output of Mammal5:

```
Mammal constructor ...
Mammal constructor ...
Dog constructor ...
```