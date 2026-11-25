The problem is not that you have such specific functions; it is that you are trying to get at them with the base class pointer. In an ideal world, when you have such a pointer you would not try to get at those functions.

But this is not an ideal world, and at times, you find yourself with a collection of base objects—for example, a zoo full of mammals. At one point or another, you might realize you have a Cat object and you want the darn thing to purr. In this case, there might be only one thing to do: cheat.

To cheat, cast your base class pointer to your derived type. You say to the compiler, “Look, compiler, I am the programmer and know this is really a cat, so go and do what I tell you.”

To make this work, you’ll use the dynamic_cast operator. This operator ensures that when you cast, you cast safely.

Here’s how it works: If you have a pointer to a base class, such as Mammal, and you assign to it a pointer to a derived class, such as Cat, you can use the Mammal pointer polymorphically to access virtual functions. Then, if you need to get at the Cat object to call, for example, the purr() method, you create a Cat pointer using the dynamic_cast operator to do so. At runtime, the base pointer is examined. If the conversion is proper, your new Cat pointer is fine. If the conversion is improper, if you didn’t really have a Cat object after all, your new pointer will be null. The Mammal13 program in Listing 18.2 illustrates this.

# LISTING 18.2 The Full Text of Mammal113.cpp

```
1: #include <iostream>
2:
3: class Mammal
4: {
5: public:
6: Mammal():age(1) { std::cout << "Mammal constructor ...\n"; }
7: virtual ~Mammal() { std::cout << "Mammal destructor ...\n"; }
8: virtual void speak() const { std::cout << "Mammal speak!\n"; }
9:
10: protected:
11: int age;
12: };
13:
14: class Cat: public Mammal
15: {
16: public:
17: Cat() { std::cout << "Cat constructor ...\n"; }
18: ~Cat() { std::cout << "Cat destructor ...\n"; }
19: void speak() const { std::cout << "Meow!\n"; }
20: void purr() const { std::cout << "Rrrrrrrrrr!\n"; }
21: };
22:
23: class Dog: public Mammal
24: {
```