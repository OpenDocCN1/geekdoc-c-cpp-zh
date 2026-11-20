
## What You'll Learn in This Hour:

- What virtual member functions are
- How to use virtual destructors and copy constructors
- How virtual member functions enable you to use your base classes polymorphically
- The costs and dangers in using virtual member functions

## Polymorphism Implemented with Virtual Member Functions

The previous hour emphasized the fact that a `Dog` object is a `Mammal` object. This meant that the `Dog` object inherited the attributes (data) and capabilities (member functions) of its base class. The relationship between a base class and derived class runs deeper than that in C++.

Polymorphism allows derived objects to be treated as if they were base objects. For example, suppose you create specialized `Mammal` types such as `Dog`, `Cat`, `Horse`, and so forth. All these derive from `Mammal`, and `Mammal` has a number of member functions factored out of the derived classes. One such function is `speak()`, which implements the capability of all mammals to make noise.

You'd like to teach each of the derived types to specialize how they speak. A dog says “woof,” a cat says “meow,” and so forth. Each class must be able to override how it implements the `speak()` member function.

At the same time, when you have a collection of `Mammal` objects such as a `Farm` with `Dog`, `Cat`, `Horse`, and `Cow` objects, you want the farm to be able to tell each of these objects to `speak()` without knowing or caring about the details of how they implement the `speak()` function. When you treat these objects as if they are all mammals by calling the `Mammal::speak()` function, you are treating them polymorphically.

> NOTE
> Polymorphism is an unusual word that means the ability to take many forms. It comes from the roots poly, which means many, and morph, which means form. You are dealing with Mammal in its many forms.

You can use polymorphism to declare a pointer to Mammal and assign to it the address of a Dog object you create on the heap. Because a Dog “is a” Mammal, the following is perfectly legal:

```
Mammal* pMammal = new Dog;
```

You then can use this pointer to invoke any member function on Mammal. What you would like is for those functions that are overridden in Dog to call the correct function.

Virtual member functions let you do that. When you treat these objects polymorphically, you call the member function on the Mammal pointer and don’t know or care what the actual object is or how it implements its function.

A virtual member function is declared with the virtual keyword. Here’s an example from this hour’s first project:

```
virtual void speak() const { std::cout << "Mammal speak!\n"; }
```

## LISTING 17.1 The Full Text of Mammal8.cpp

```cpp
1: #include <iostream>
2:
3: class Mammal
4: {
5: public:
6:   Mammal():age(1) { std::cout << "Mammal constructor ...\n"; }
7:   ~Mammal() { std::cout << "Mammal destructor ...\n"; }
8:   void move() const { std::cout << "Mammal, move one step\n"; }
9:   virtual void speak() const { std::cout << "Mammal speak!\n"; }
10:
11: protected:
12:   int age;
13: };
14:
15: class Dog : public Mammal
16: {
17: public:
18:   Dog() { std::cout << "Dog constructor ...\n"; }
19:   ~Dog() { std::cout << "Dog destructor ...\n"; }
20:   void wagTail() { std::cout << "Wagging tail ...\n"; }
21:   void speak() const { std::cout << "Woof!\n"; }
22:   void move() const { std::cout << "Dog moves 5 steps ...\n"; }
23: };
24:
25:   int main()
26:   {
27:     Mammal *pDog = new Dog;
28:     pDog->move();
29:     pDog->speak();
30:     return 0;
31:   }
```

Mammal8 displays this output:

```
Mammal constructor ...
Dog constructor ...
Mammal, move one step
Woof!
```

On line 9, Mammal is provided a virtual member function called speak(). The designer of the class thereby signals that she expects this class to eventually be another class's base type. The derived class will probably want to override this function.

On line 27, a pointer to Mammal is created, pDog, but it is assigned the address of a new Dog object. Because a Dog is a Mammal, this is a legal assignment. The pointer then is used to call the move() function. Because the compiler knows pDog only to be a Mammal, it looks to the Mammal object to find the move() function.

Next, the pointer calls the speak() function. Because speak() is virtual, the speak() function overridden in Dog is invoked.

As far as the calling function knew, it had a Mammal pointer, but a function of Dog was called. In fact, if you have an array of pointers to Mammal, each of which points to a subclass of Mammal, you can call each in turn and the correct function is called. The Mammal9 program (Listing 17.2) illustrates this idea.

## LISTING 17.2 The Full Text of Mammal9.cpp

```cpp
1: #include <iostream>
2:
3: class Mammal
4: {
5: public:
6:     Mammal():age(1) { }
7:     ~Mammal() { }
8:     virtual void speak() const { std::cout << "Mammal speak!\n"; }
9: protected:
10:     int age;
11: };
12:
13: class Dog : public Mammal
14: {
15: public:
16:     void speak() const { std::cout << "Woof!\n"; }
17: };
18:
19: class Cat : public Mammal
20: {
21: public:
22:     void speak() const { std::cout << "Meow!\n"; }
23: };
24:
25: class Horse : public Mammal
26: {
27: public:
28:     void speak() const { std::cout << "Whinny!\n"; }
29: };
30:
31: class Pig : public Mammal
32: {
33: public:
34:     void speak() const { std::cout << "Oink!\n"; }
35: };
36:
37: int main()
38: {
39:     Mammal* array[5];
40:     Mammal* ptr;
41:     int choice, i;
42:     for (i = 0; i < 5; i++)
43:     {
44:         std::cout << "(1) dog (2) cat (3) horse (4) pig: ";
45:         std::cin >> choice;
46:         switch (choice)
47:         {
48:         case 1:
49:             ptr = new Dog;
50:             break;
51:         case 2:
52:             ptr = new Cat;
53:             break;
54:         case 3:
55:             ptr = new Horse;
56:             break;
57:         case 4:
58:             ptr = new Pig;
59:             break;
60:         default:
61:             ptr = new Mammal;
62:             break;
63:         }
64:         array[i] = ptr;
65:     }
66:     for (i=0; i < 5; i++)
67:     {
68:         array[i]->speak();
69:     }
70:     return 0;
71: }
```

Here's a sample run of the Mammal9 program:

```
(1) dog (2) cat (3) horse (4) pig: 1
(1) dog (2) cat (3) horse (4) pig: 3
(1) dog (2) cat (3) horse (4) pig: 4
(1) dog (2) cat (3) horse (4) pig: 2
(1) dog (2) cat (3) horse (4) pig: 5
Woof!
Whinny!
Oink!
Meow!
Mammal speak!
```

This stripped-down program, which provides only the barest functionality to each class, illustrates virtual member functions in their purest form. Four classes are declared (Dog, Cat, Horse, and Pig), all derived from Mammal.

On line 8, Mammal's speak() function is declared to be virtual. On lines 16, 22, 28, and 34, the four derived classes override the implementation of speak().

The user is prompted to pick which objects to create, and the pointers are added to the array in the for loop that begins on line 42.

> Note that at compile time it is impossible to know which objects will be created, and therefore, which speak() member functions will be invoked. The pointer ptr is bound to its object at runtime. This is called late binding or runtime binding, as opposed to static binding or compile-time binding.

## How Virtual Member Functions Work

When a derived object, such as a Dog object, is created, first the constructor for the base class is called, and then the constructor for the derived class is called. Figure 17.1 shows what the Dog object looks like after it is created. Note that the Mammal part of the object is contiguous in memory with the Dog part.

![](img/c6e027e41207f35531fd98ccb36ed4fe_269_0.png)

**FIGURE 17.1** The Dog object after it is created.

When a virtual function is created in an object, the object must keep track of that function. Many compilers build a virtual function table, called a v-table. One of these is kept for each type, and each object of that type keeps a virtual table pointer (called a v-pointer or vptr), which points to that table.

Each object's v-pointer points to the v-table that, in turn, has a pointer to each of the virtual member functions. When the Mammal part of the Dog is created, the v-pointer is initialized to point to the virtual member functions for Mammal, as shown in Figure 17.2.

![](img/c6e027e41207f35531fd98ccb36ed4fe_269_1.png)

**FIGURE 17.2** The v-table of a Mammal.
