
```
27:
28: class Dog : public Mammal
29: {
30: public:
31: // constructors
32: Dog();
33: Dog(int age);
34: Dog(int age, int weight);
35: Dog(int age, BREED breed);
36: Dog(int age, int weight, BREED breed);
37: ~Dog();
38:
39: // accessors
40: BREED getBreed() const { return breed; }
41: void setBreed(BREED newBreed) { breed = newBreed; }
42:
43: // other member functions
44: void wagTail() { std::cout << "Tail wagging ...\n"; }
45: void begForFood() { std::cout << "Begging for food ...\n"; }
46:
47: private:
48: BREED breed;
49: };
50:
51: Mammal::Mammal() :
52: age(1),
53: weight(5)
54: {
55: std::cout << "Mammal constructor ...\n";
56: }
57:
58: Mammal::Mammal(int age) :
59: age(age),
60: weight(5)
61: {
62: std::cout << "Mammal(int) constructor ...\n";
63: }
64:
65: Mammal::~Mammal()
66: {
67: std::cout << "Mammal destructor ...\n";
68: }
69:
70: Dog::Dog() :
71: Mammal(),
72: breed(YORKIE)
73: {
74: std::cout << "Dog constructor ...\n";
75: }
76: Dog::Dog(int age):
77: Mammal(age),
78: breed(YORKIE)
79: {
80: std::cout << "Dog(int) constructor ...\n";
81: }
82:
83: Dog::Dog(int age, int newWeight):
84: Mammal(age),
85: breed(YORKIE)
86: {
87: weight = newWeight;
88: std::cout << "Dog(int, int) constructor ...\n";
89: }
90:
91: Dog::Dog(int age, int newWeight, BREED breed):
92: Mammal(age),
93: breed(breed)
94: {
95: weight = newWeight;
96: std::cout << "Dog(int, int, BREED) constructor ...\n";
97: }
98:
99: Dog::Dog(int age, BREED newBreed):
100: Mammal(age),
101: breed(newBreed)
102: {
103: std::cout << "Dog(int, BREED) constructor ...\n";
104: }
105:
106: Dog::~Dog()
107: {
108: std::cout << "Dog destructor ...\n";
109: }
110:
111: int main()
112: {
113: Dog fido;
114: Dog rover(5);
115: Dog buster(6, 8);
116: Dog yorkie(3, YORKIE);
117: Dog dobbie(4, 20, DOBERMAN);
118: fido.speak();
119: rover.wagTail();
120: std::cout << "Yorkie is "
121: << yorkie.getAge() << " years old\n";
122:
123: std::cout << "Dobbie weighs "
124:<< dobbie.getWeight() << " pounds\n";
125: return 0;
126: }
```

The Mammal4 program displays the following output, which has line numbers added so that they can be referenced in this section:

```
1: Mammal constructor ...
2: Dog constructor ...
3: Mammal(int) constructor ...
4: Dog(int) constructor ...
5: Mammal(int) constructor ...
6: Dog(int, int) constructor ...
7: Mammal(int) constructor ...
8: Dog(int, BREED) constructor ...
9: Mammal(int) constructor ...
10: Dog(int, int, BREED) constructor ...
11: Mammal sound!
12: Tail wagging ...
13: Yorkie is 3 years old
14: Dobbie weighs 20 pounds
15: Dog destructor ...
16: Mammal destructor ...
17: Dog destructor ...
18: Mammal destructor ...
19: Dog destructor ...
20: Mammal destructor ...
21: Dog destructor ...
22: Mammal destructor ...
23: Dog destructor ...
24: Mammal destructor ...
```

In Listing 16.4, Mammal's constructor has been overloaded on line 10 to take an integer, the Mammal object's age. The implementation on lines 58-63 initializes age with the value passed into the constructor and weight with the value 5.

Dog has overloaded five constructors on lines 32-36. The first is the default constructor. The second takes the age, which is the same parameter that the Mammal constructor takes. The third constructor takes both the age and the weight; the fourth takes the age and breed; and the fifth takes the age, weight, and breed.

> NOTE
> 
> Note that on line 71 of Listing 16.4, Dog's default constructor calls Mammal's default constructor. Although it is not strictly necessary to do this, it serves to demonstrate that you intended to call the base constructor, which takes no parameters. The base constructor would be called in any case, but actually doing so makes your intentions explicit.

The implementation for the Dog constructor, which takes an integer, is on lines 77-82. In its initialization phase, Dog initializes its base class, passing in the parameter; and then it initializes its breed.

Another Dog constructor is on lines 84-90. This one takes two parameters. It initializes its base class by calling the appropriate constructor, but this time also assigns weight to its base class's variable weight. Note that you cannot assign to the base class variable in the initialization phase. So, you cannot write this code:

```
Dog::Dog(int age, int newWeight):
    Mammal(age),
    breed(YORKIE),
    weight(newWeight) // error!
    {
    std::cout << "Dog(int, int) constructor ...\n";
    }
```

Why? You are not allowed to initialize a value in the base class. Similarly, you may not write the following:

```
Dog::Dog(int newAge, int newWeight):
    Mammal(newAge, newWeight), // error!
    breed(YORKIE)
    {
    std::cout << "Dog(int, int) constructor ...\n";
    }
```

Mammal does not have a constructor that takes the weight parameter. You must do this assignment within the body of the Dog constructor.

```
Dog::Dog(int newAge, int newWeight):
    Mammal(newAge), // base constructor
    breed(YORKIE) // initialization
    {
    weight = newWeight; // assignment
    }
```

Walk through the remaining constructors to make sure you are comfortable with how they work. Take note of what is initialized and what must wait for the body of the constructor.

The output has been numbered so that each line can be referred to in this analysis. Lines 1-2 of the output represent the instantiation of fido, using the default constructor.

In the output, lines 3-4 represent the creation of rover. Lines 5-6 represent buster. Note that the Mammal constructor that was called is the constructor that takes one integer, but the Dog constructor is the constructor that takes two integers.

After all the objects are created, they are used and then go out of scope. As each of the five objects is destroyed, first the Dog destructor and then the Mammal destructor is called.

This is an example of overloading base class member functions within a derived class.

## Overriding Functions

A Dog object has access to all the member functions in class Mammal, as well as to any member functions, such as wagTail(), that the declaration of the Dog class might add. It also can override a base class function. Overriding a function means changing the implementation of a base class function in a derived class. When you make an object of the derived class, the correct function is called.

When a derived class creates a member function with the same return type and signature as a member function in the base class, but with a new implementation, it is said to be overriding that function.

When you override a function, it must agree in return type and in signature with the function in the base class. The signature is the function prototype other than the return type: that is, the name, the parameter list, and the keyword const, if used.

The signature of a function is its name, and the number and type of its parameters. The signature does not include the return type.

The Mammal5 program (Listing 16.5) illustrates what happens when the Dog class overrides the speak() member function in the Mammal class. To save room, the accessor functions have been left out of these classes.

## LISTING 16.5 The Full Text of Mammal5.cpp

```
1: #include <iostream>
2:
3: enum BREED { YORKIE, CAIRN, DANDIE, SHETLAND, DOBERMAN, LAB };
4: class Mammal
5: {
6: public:
7:   // constructors
8:   Mammal() { std::cout << "Mammal constructor ...\n"; }
9:   ~Mammal() { std::cout << "Mammal destructor ...\n"; }
10:
11:   // other member functions
12:   void speak() const { std::cout << "Mammal sound!\n"; }
13:   void sleep() const { std::cout << "Shhh. I'm sleeping.\n"; }
14:
15: protected:
int age;
int weight;
};
class Dog : public Mammal
{
public:
    // constructors
    Dog() { std::cout << "Dog constructor ...\n"; }
    ~Dog() { std::cout << "Dog destructor ...\n"; }
    // other member functions
    void wagTail() { std::cout << "Tail wagging ...\n"; }
    void begForFood() { std::cout << "Begging for food ...\n"; }
    void speak() const { std::cout << "Woof!\n"; }
private:
    BREED breed;
};
int main()
{
    Mammal bigAnimal;
    Dog fido;
    bigAnimal.speak();
    fido.speak();
    return 0;
}
```

Here's the output of Mammal5:
Mammal constructor ...
Mammal constructor ...
Dog constructor ...
Mammal sound!
Woof!
Dog destructor ...
Mammal destructor ...
Mammal destructor ...

On line 31, the Dog class overrides the speak() member function of the Mammal class, causing Dog objects to say "Woof!" when the function is called. On line 39, a Mammal object is created, causing the first line of output to be displayed when the Mammal constructor is called. On line 40, a Dog object is created, causing the next two lines of output, where the Mammal constructor and then the Dog constructor are called.
