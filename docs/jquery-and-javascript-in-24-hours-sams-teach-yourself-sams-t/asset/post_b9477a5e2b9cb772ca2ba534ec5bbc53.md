
```cpp
42: virtual ~Fish()
43: { std::cout << "Fish destructor ...\n"; }
44: virtual void sleep() const
45: { std::cout << "Fish snoring ...\n"; }
46: virtual void eat() const
47: { std::cout << "Fish feeding ...\n"; }
48: virtual void reproduce() const
49: { std::cout << "Fish laying eggs ...\n"; }
50: virtual void move() const
51: { std::cout << "Fish swimming ...\n"; }
52: virtual void speak() const { }
53: };
54:
55: class Horse : public Mammal
56: {
57: public:
58: Horse(int newAge, COLOR newColor):
59: Mammal(newAge), color(newColor)
60: { std::cout << "Horse constructor ...\n"; }
61: virtual ~Horse()
62: { std::cout << "Horse destructor ...\n"; }
63: virtual void speak() const
64: { std::cout << "Whinny!\n"; }
65: virtual COLOR getColor() const
66: { return color; }
67: virtual void eat() const
68: { std::cout << "Horse eating ...\n"; }
69: virtual void move() const
70: { std::cout << "Horse running ...\n"; }
71: protected:
72: COLOR color;
73: };
74:
75: class Dog : public Mammal
76: {
77: public:
78: Dog(int newAge, COLOR newColor) :
79: Mammal(newAge), color(newColor)
80: { std::cout << "Dog constructor ...\n"; }
81: virtual ~Dog()
82: { std::cout << "Dog destructor ...\n"; }
83: virtual void speak() const
84: { std::cout << "Woof!\n"; }
85:
86: virtual void sleep() const
87: {
88:     std::cout << "Dog snoring ...\n";
89: }
90: virtual void eat() const
91: {
92:     std::cout << "Dog eating ...\n";
93: }
94: virtual void move() const
95: {
96:     std::cout << "Dog running...\n";
97: }
98: virtual void reproduce() const
99: {
100:     std::cout << "Dogs reproducing ...\n";
101: }
102:
103: protected:
104:
105:     COLOR color;
106:
107: };
108:
109: int main()
110: {
111:     Animal *pAnimal = 0;
112:     int choice;
113:     bool fQuit = false;
114:
115:     while (1)
116:     {
117:         std::cout << "(1) Dog (2) Horse (3) Fish (0) Quit: ";
118:         std::cin >> choice;
119:
120:         switch (choice)
121:         {
122:             case 1:
123:                 pAnimal = new Dog(5, Brown);
124:                 break;
125:             case 2:
126:                 pAnimal = new Horse(4, Black);
127:                 break;
128:             pAnimal->speak();
129:             pAnimal->eat();
130:             pAnimal->reproduce();
131:             pAnimal->move();
132:             pAnimal->sleep();
133:
134:             delete pAnimal;
135:             std::cout << "\n";
136:         }
137:         return 0;
138:     }
```

Here's sample output from a run of the program:

```
(1) Dog (2) Horse (3) Fish (0) Quit: 1
Animal constructor ...
Mammal constructor ...
Dog constructor ...
Woof!
Dog eating ...
Dogs reproducing ...
Dog running ...
Dog snoring ...
Dog destructor ...
Mammal destructor ...
Animal destructor ...
(1) Dog (2) Horse (3) Fish (0) Quit: 0
```

On lines 5-19, the abstract data type Animal is declared. Animal has non-pure virtual accessors for age, which are shared by all Animal objects. It has five pure virtual functions: sleep(), eat(), reproduce(), move(), and speak().

Mammal derives from Animal and is declared on lines 27-35. It adds no data. It overrides reproduce() however, providing a common form of reproduction for all Mammal objects. Fish must override reproduce() because Fish derives directly from Animal and cannot take advantage of Mammal reproduction.

Mammal classes no longer have to override the reproduce() function, but they are free to do so if they choose (as Dog does on lines 94-95). Fish, Horse, and Dog all override the remaining pure virtual functions so that objects of their type can be instantiated.

In the body of the program, an Animal pointer is used to point to the various derived objects in turn. The virtual member functions are invoked and the correct function is called in the derived class, based on the runtime binding of the pointer.

It would cause a compile-time error to try to instantiate an Animal or a Mammal, because both are abstract data types.

## Which Types Are Abstract?

In one program, the class Animal is abstract; in another it is not. What determines whether to make a class abstract? The answer to this question is decided not by any real-world, intrinsic factor, but by what makes sense in the design of your program. If you are writing a program that depicts a farm or a zoo, you might want `Animal` to be an abstract data type but `Dog` to be a class from which you can instantiate objects.

On the other hand, if you are making an animated kennel, you might want to keep `Dog` as an abstract data type and only instantiate types of dogs: retrievers, terriers, and so forth. The level of abstraction is a function of how finely you need to distinguish your types.

## Summary

During this hour, you learned about abstract data types and pure virtual functions, two aspects of the C++ language that make its support for object-oriented programming more robust.

An abstract data type is a class that cannot be implemented as an object. Instead, it defines common member variables and functions for its derived classes.

A function becomes a pure virtual function by adding `= 0` to the end of its declaration. If a class contains at least one pure function, the class is an abstract data type.

The compiler will not allow objects of an abstract data type to be instantiated.

## Q&A

**Q. Why is dynamic casting bad?**

**A.** The point of virtual functions is to let the virtual table, rather than the programmer, determine the runtime type of the object.

**Q. Why bother making an abstract data type? Why not just make it non-abstract and avoid creating any objects of that type?**

**A.** The purpose of many of the conventions in C++ is to enlist the compiler in finding bugs to avoid runtime bugs in completed code. Making a class abstract by giving it pure virtual functions causes the compiler to flag any objects created of that abstract type as errors. It also means that you can share the abstract data types with other applications or programmers.

**Q. Has anyone ever studied Silbo, the whistling language used on Gomera in the Canary Islands?**

**A.** The best reference on the topic of Silbo Gomero and similar forms of speech is Whistled Languages, a 1976 book by R. G. Busnel and A. Classe that's available at many public libraries.

Silbo allows shepherds to communicate over deep ravines and narrow valleys at distances of 3 miles or more. The language has fallen into disuse on the island of 21,000.

The disappearance of rural society and the introduction of the phone reduced the Gomeran whistle to being used primarily in demonstrations (although these days schoolchildren are being taught it).

A speaker of Silbo Gomero is referred to in Spanish as a silbador.

## Workshop

After learning more about polymorphism, answer a few questions and do a couple of exercises to firm up your knowledge.

## Quiz

- 1. Is there a difference between a virtual member function and an overridden member function in the base class?
  
  - A. Yes
  - B. No
  - C. Reply hazy, try again

- 2. What makes an abstract data type abstract?
  
  - A. The `abstract` keyword
  - B. It has at least one pure virtual function
  - C. It has all pure virtual functions

- 3. Is it OK to supply base class member functions that apply only to specific derived classes?
  
  - A. Yes
  - B. No
  - C. It varies

## Answers

- 1. **A.** A virtual function expects to be overridden in the derived classes. An overridden function does not have to be in derived classes.

- 2. **B.** The class is abstract because it has at least one pure virtual function that cannot be called directly. Because of that function, you cannot create a concrete example of that class and must derive a class from the abstract with the proper member functions and instantiate from the derived class.

- 3. **B.** Base class member functions that apply only to some classes make it much harder to use derived objects. The function only can be called after checking the data type of each object.
