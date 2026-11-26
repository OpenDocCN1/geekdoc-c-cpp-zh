
## 4. What is the nature of inheritance with this code snippet? Would your answer be different if `Derived` were a `struct` instead?

```
class Derived: Base
{
    // ... Derived members
};
```

## 5. BUG BUSTERS: What is the problem in this code?

```
class Derived: public Base
{
    // ... Derived members
};
void SomeFunc(Base value)
{
    // ...
}
```

## Lesson 11. Polymorphism

Having learned the basics of inheritance, creating an inheritance hierarchy, and understanding that public inheritance essentially models an is-a relationship, it’s time to move on to consuming this knowledge in learning the holy grail of object-oriented programming: polymorphism.

In this lesson, you find out

- What polymorphism actually means
- What virtual functions do and how to use them
- What abstract base classes are and how to declare them
- What virtual inheritance means and where you need it

### Basics of Polymorphism

“Poly” is Greek for many, and “morph” means form. Polymorphism is a feature of object-oriented languages that allows objects of different types to be treated similarly. This lesson focuses on polymorphic behavior that can be implemented in C++ via the inheritance hierarchy, also known as subtype polymorphism.

### Need for Polymorphic Behavior

In Lesson 10, “Implementing Inheritance,” you found out how Tuna and Carp inherit the public method Swim() from Fish, as shown in Listing 10.1. It is, however, possible that both Tuna and Carp provide their own Tuna::Swim() and Carp::Swim() methods to make Tuna and Carp different swimmers. However, as each of them is also a Fish, if a user with an instance of Tuna uses the base class type to invoke Fish::Swim(), he ends up executing only the generic part Fish::Swim(), and not Tuna::Swim(), even though that base class instance Fish is a part of an instance of Tuna. This problem is demonstrated in Listing 11.1.

### Note

> All the code samples in this lesson have been stripped to the bare essentials required to explain the topic in question and to keep the number of lines of code to a minimum to improve readability.

> When you are programming, you should program your classes correctly and create inheritance hierarchies that make sense, keeping the design and purpose of the application in perspective.

### Input

### Listing 11.1 Invoking Methods Using an Instance of the Base Class Fish That Belongs to Tuna

```
#include <iostream>
using namespace std;
class Fish
{
public:
    void Swim()
    {
        cout << "Fish swims! " << endl;
    }
};
class Tuna: public Fish
{
public:
    // override Fish::Swim
    void Swim()
    {
        cout << "Tuna swims!" << endl;
    }
};

void MakeFishSwim(Fish& inputFish)
{
    // calling Fish::Swim
    inputFish.Swim();
}

int main()
{
    Tuna myDinner;

    // calling Tuna::Swim
    myDinner.Swim();

    // sending Tuna as Fish
    MakeFishSwim(myDinner);

    return 0;
}
```

### Output

Tuna swims!
Fish swims!

### Analysis

The class Tuna specializes the class Fish via public inheritance, as shown in Line 12. It also overrides Fish::Swim() (main() makes a direct call to Tuna::Swim() in Line 33 and passes myDinner(of type Tuna) as a parameter to MakeFishSwim(), which interprets it as a reference Fish, as shown in the declaration in Line 22. In other words, MakeFishSwim(Fish) doesn't care if the object sent was a Tuna, handles it as a Fish, and invokes Fish::Swim(). So, the second line of output indicates that the same object Tuna produced the output of a Fish, not indicating any specialization thereof (and could as well be a Carp).

What the user would ideally expect is that an object of type Tuna behaves like a tuna even if the method invoked is Fish::Swim(). In other words, when inputFish.Swim() is invoked in Line 25, the user expects it to execute Tuna::Swim(). Such polymorphic behavior where an object of base class Fish can behave as its actual type, that is, derived class Tuna can be implemented by making Fish::Swim() a virtual function.

### Polymorphic Behavior Implemented Using Virtual Functions

You have access to an object of type Fish via pointer Fish* or reference Fish&. This object could have been instantiated solely as a Fish, or it could be part of a Tuna or Carp that inherits from Fish. You don't know (and don't care). You invoke the method Swim() using this pointer or reference, like this:

```
pFish->Swim();
myFish.Swim();
```

What you expect is that the object Fish swims as a Tuna if it is part of a Tuna, as a Carp if it is part of a Carp, or as an anonymous Fish if it wasn't instantiated as part of a specialized class such as Tuna or Carp. You can ensure this by declaring the function Swim() in the base class Fish as a virtual function:

```
class Base
{
    virtual ReturnType FunctionName (Parameter List);
};
class Derived: public Base
{
    ReturnType FunctionName (Parameter List);
};
```

Use of the keyword virtual means that the compiler ensures that any overriding variant of the requested base class method is invoked. Thus, if Swim() is declared virtual, invoking myFish.Swim() (myFish being of type Fish) results in Tuna::Swim() being executed, as demonstrated in Listing 11.2.

### Input

### Listing 11.2 The Effect of Declaring Fish::Swim() as a virtual Method

```
0: #include <iostream>
1: using namespace std;
2:
3: class Fish
4: {
5: public:
6:     virtual void Swim()
7:     {
8:         cout << "Fish swims!" << endl;
9:     }
10: };
11:
12: class Tuna: public Fish
13: {
14: public:
15:     // override Fish::Swim
16:     void Swim()
17:     {
18:         cout << "Tuna swims!" << endl;
19:     }
20: };
21:
22: class Carp: public Fish
23: {
24: public:
25:     // override Fish::Swim
26:     void Swim()
27:     {
28:         cout << "Carp swims!" << endl;
29:     }
30: };
31:
32: void MakeFishSwim(Fish& inputFish)
33: {
34:     // calling virtual method Swim()
35:     inputFish.Swim();
36: }
37:
38: int main()
39: {
40:     Tuna myDinner;
41:     Carp myLunch;
42:     // sending Tuna as Fish
43:     MakeFishSwim(myDinner);
44:
45:     // sending Carp as Fish
46:     MakeFishSwim(myLunch);
47:
48:     return 0;
49: }
```

### Output

Tuna swims!
Carp swims!

### Analysis

The implementation of the function `MakeFishSwim(Fish&)` has not changed one bit since Listing 11.1. However, the output it produces is dramatically different. For one thing, `Fish::Swim()` has not been invoked at all because of the presence of overriding variants `Tuna::Swim()` and `Carp::Swim()` that have taken priority over `Fish::Swim()`, because the latter has been declared as a `virtual` function. This is a very important development. It implies that even without knowing the exact type of `Fish` being handled, the implementation `MakeFishSwim()` could result in different implementations of `Swim()` defined in different derived classes being invoked, given only a base class instance.

This is polymorphism: treating different fishes as a common type `Fish` but ensuring that the right implementation of `Swim()` supplied by the derived types is executed.

### Need for Virtual Destructors

There is a more sinister side to the feature demonstrated by Listing 11.1: unintentionally invoking base class functionality of an instance of type derived, when a specialization is available. What happens when a function calls the operator `delete` using a pointer of type `Base*` that actually points to an instance of type `Derived`?

Which destructor would be invoked? See Listing 11.3.

### Input

### Listing 11.3 A Function That Invokes the Operator `delete` on `Base*`

```
0: #include <iostream>
1: using namespace std;
2:
3: class Fish
4: {
5: public:
6: Fish()
7: {
8: cout << "Constructed Fish" << endl;
9: }
10: ~Fish()
11: {
12: cout << "Destroyed Fish" << endl;
13: }
14: };
15:
16: class Tuna: public Fish
17: {
18: public:
19: Tuna()
20: {
21: cout << "Constructed Tuna" << endl;
22: }
23: ~Tuna()
24: {
25: cout << "Destroyed Tuna" << endl;
26: }
27: };
28:
29: void DeleteFish(Fish* pFish)
30: {
31: delete pFish;
32: }
33:
34: int main()
35: {
36: cout << "Allocating a Tuna on the free store:" << endl;
37: Tuna* pTuna = new Tuna;
38: cout << "Deleting the Tuna: " << endl;
39: DeleteFish(pTuna);
40:
41: cout << "Instantiating a Tuna on the stack:" << endl;
42: Tuna myDinner;
43: cout << "Automatic destruction as it goes out of scope: \n";
44:
45: return 0;
46: }
```

### Output

Allocating a Tuna on the free store:
