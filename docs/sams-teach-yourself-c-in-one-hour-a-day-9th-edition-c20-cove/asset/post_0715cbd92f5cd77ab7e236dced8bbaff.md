
```
14:
15: public:
16:     virtual void DoSomething() {}
17: };
18:
19: int main()
20: {
21:     cout << "sizeof(SimpleClass) = " << sizeof(SimpleClass) << endl;
22:     cout << "sizeof(Base) = " << sizeof(Base) << endl;
23:
24:     return 0;
25: }
```

### Output

32-bit compiler output:

```
sizeof(SimpleClass) = 8
sizeof(Base) = 12
```

64-bit compiler output:

```
sizeof(SimpleClass) = 8
sizeof(Base) = 16
```

### Analysis

This example has been stripped to the bare minimum. You see two classes, SimpleClass and Base, that are identical in the types and number of members. However, Base has the function DoSomething() declared as virtual. The difference in adding this virtual keyword is that the compiler generates a virtual function table for the class Base and a reserved place for a pointer to the VFT in Base as a hidden member. This pointer consumes the 4 extra bytes in my 32-bit system. The output proves that the presence of a hidden pointer inserted by the compiler for a class has at least one virtual function.

### Note

C++ also enables you to query a pointer base* if it is of type derived* by using casting the operator dynamic_cast and then performing conditional execution on the basis of the result of the query. This process, called runtime type identification (RTTI), should ideally be avoided even though it is supported by most C++ compilers. Needing to know the type of a derived class object behind a base class pointer is commonly considered poor programming practice.

RTTI and dynamic_cast are discussed in Lesson 13, “Casting Operators.”

## Abstract Base Classes and Pure Virtual Functions

A base class that cannot be instantiated is called an _abstract base class_. Such a base class fulfills only one purpose: to be used in an inheritance hierarchy by a class that derives from it. C++ allows you to create an abstract base class using pure virtual functions.

A virtual method is said to be _pure virtual_ when it has a declaration like this:

```cpp
class AbstractBase
{
public:
    virtual void DoSomething() = 0; // pure virtual method
};
```

This declaration essentially tells the compiler that `DoSomething()` needs to be implemented by the class that derives from `AbstractBase`:

```cpp
class Derived: public AbstractBase
{
public:
    void DoSomething() // pure virtual fn. must be implemented
    {
        cout << "Implemented virtual function" << endl;
    }
};
```

Thus, the `AbstractBase` class has ensured that the `Derived` class is required to supply an implementation for the virtual method `DoSomething()`. This functionality, where a base class can enforce support of methods with a specified name and signature in classes that derive from it, is that of an interface. Think of a `Fish` again. Imagine a `Tuna` that cannot swim fast because `Tuna` did not override `Fish::Swim()`. This would be a failed implementation and a flaw. Making the class `Fish` an abstract base class with `Swim` as a pure virtual function ensures that `Tuna`, which derives from `Fish`, implements `Tuna::Swim()` and swims like a `Tuna` and not just any `Fish`. See Listing 11.6.

### Input

### Listing 11.6 The Fish Class as an Abstract Base Class for Tuna and Carp

```cpp
0: #include <iostream>
1: using namespace std;
2:
3: class Fish
4: {
5:   public:
6:     // define a pure virtual function Swim
7:     virtual void Swim() = 0;
8:   };
9:
10: class Tuna: public Fish
11: {
12: public:
13: void Swim()
14: {
15: cout << "Tuna swims fast in the sea! " << endl;
16: }
17: };
18:
19: class Carp: public Fish
20: {
21: void Swim()
22: {
23: cout << "Carp swims slow in the lake!" << endl;
24: }
25: };
26:
27: void MakeFishSwim(Fish& inputFish)
28: {
29: inputFish.Swim();
30: }
31:
32: int main()
33: {
34: // Fish myFish; // Fails, cannot instantiate an ABC
35: Carp myLunch;
36: Tuna myDinner;
37:
38: MakeFishSwim(myLunch);
39: MakeFishSwim(myDinner);
40:
41: return 0;
42: }
```

### Output

Carp swims slow in the lake!
Tuna swims fast in the sea!

### Analysis

The first line in main(), Line 34 (which is commented out), is significant. It demonstrates that the compiler does not allow you to create an instance of an abstract base class Fish. It expects something concrete, such as a specialization of Fish—for example, Tuna—which makes sense even in the real-world arrangement of things. Thanks to the pure virtual function Fish::Swim() declared in Line 7, both Tuna and Carp are forced into implementing Tuna::Swim() and Carp::Swim(). Lines 27 through 30, which implement MakeFishSwim(Fish), demonstrate that even if an abstract base class cannot be instantiated, you can use it as a reference or a pointer. Abstract base classes are thus a very good mechanism for declaring functions that you expect derived classes to implement and fulfill. If a class trout that derived from Fish forgets to implement Trout::Swim(), the compilation also fails.

> **Note**
> 
> Abstract base classes are often simply called ABCs. ABCs help enforce certain design constraints on a program.

## Using Virtual Inheritance to Solve the Diamond Problem

In Lesson 10, you saw the curious case of a platypus that is part mammal, part bird, and part reptile. This is an example where a class, Platypus, needs to inherits from the classes Mammal, Bird, and Reptile. However, each of these in turn inherits from a more generic class, Animal, as illustrated in Figure 11.2.

| Class | Attributes |
|-------|------------|
| Animal | Can move |
| Mammal | Feeds young milk; Covered with hair/fur; Inherited Attributes: Can move |
| Bird | Lays eggs; Has a beak/bill; Inherited Attributes: Can move |
| Reptile | Webbed feet; Venomous; Inherited Attributes: Can move |
| Platypus | Can swim; Inherited Attributes: Can move, Feeds young milk, Covered with hair/fur, Lays eggs, Has a beak/bill, Webbed feet, Venomous |

Figure 11.2 The class diagram of a platypus, demonstrating multiple inheritance.

So, what happens when you instantiate the Platypus class? How many instances of class Animal are instantiated for one instance of Platypus? Listing 11.7 helps answer this question.

### Input

### Listing 11.7 Checking for the Number of Base Class Animal Instances for One Instance of Platypus

```cpp
0: #include <iostream>
1: using namespace std;
2:
3: class Animal
4: {
5: public:
6: Animal()
7: {
8: cout << "Animal constructor" << endl;
9: }
10:
11: int age;
12: };
13:
14: class Mammal: public Animal
15: {
16: };
17: class Bird: public Animal
18: {
19: };
20: class Reptile: public Animal
21: {
22: };
23:
24: class Platypus: public Mammal, public Bird, public Reptile
25: {
26: public:
27: Platypus()
28: {
29: cout << "Platypus constructor" << endl;
30: }
31: };
32:
33: int main()
34: {
35: Platypus duckBilledP;
36: // uncomment next line of code to see compile failure because
37: // age is ambiguous: three instances of base Animal per Platypus
38: // duckBilledP.age = 25;
39:
40: return 0;
41: }
```

### Output

Animal constructor
Animal constructor
Animal constructor
Platypus constructor

### Analysis

As the output demonstrates, due to multiple inheritance and all three base classes of Platypus inheriting in turn from the class Animal, you have three instances of Animal created automatically for every instance of Platypus, as demonstrated in Line 29. This is ridiculous because Platypus is still one animal that has inherited certain attributes from Mammal, Bird, and Reptile. The problem in the number of instances of base class Animal is not limited to memory consumption alone. Animal has an integer member Animal::age (which has been kept public for explanation purposes). When you want to access Animal::age via an instance of Platypus, as shown in Line 33, you get a compilation error simply because the compiler doesn’t know whether you want to set Mammal::Animal::age or Bird::Animal::age or Reptile::Animal::age. If you so wanted, you could set all three: It can get even more ridiculous.

```
duckBilledP.Mammal::Animal::age = 25;
duckBilledP.Bird::Animal::age = 2;
duckBilledP.Reptile::Animal::age = 5;
```

Clearly, one platypus should have only one age. However, you want class Platypus to also inherit from Mammal, Bird, and Reptile. The solution is in virtual inheritance. If you expect a derived class to be used as a base class, it may be a good idea to define its relationship to the base class by using the keyword virtual:

```
class Derived1: public virtual Base
{
// ... members and functions
};
class Derived2: public virtual Base
{
// ... members and functions
};
```

Listing 11.8 shows a better class platypus (actually, a better class Mammal, class Bird, and class Reptile).

### Input

### Listing 11.8 Demonstrating How the virtual Keyword in the Inheritance Hierarchy Helps Restrict the Number of Instances of the Base Class Animal to One

```cpp
0: #include <iostream>
```
