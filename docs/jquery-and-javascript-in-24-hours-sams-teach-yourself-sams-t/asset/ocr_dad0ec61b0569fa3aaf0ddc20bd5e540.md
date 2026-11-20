In the first line of the output, the user chooses Dog. The Dog object is created on the heap in line 44. The Dog then is passed as a pointer, as a reference, and by value to the three functions. The pointer and references all invoke the virtual member functions, and the Dog->speak() member function is invoked. This is shown on the first two lines of output after the user’s choice.

The dereferenced pointer is passed by value, however. The function expects a Mammal object, so the compiler slices down the Dog object to just the Mammal part. At that point, the Mammal speak() function is called, as reflected in the third line of output after the user’s choice.

This experiment then is repeated for the Cat object, with similar results.

# Virtual Destructors

It is permitted and even common in C++ to pass a pointer to a derived object when a pointer to a base object is expected. What happens when that pointer to a derived object is deleted? If the destructor is virtual, as it should be, the right thing happens—the derived class’s destructor is called. Because the derived class’s destructor will automatically invoke the base class’s destructor, the entire object will be properly destroyed.

The rule of thumb is this: If any of the functions in your class are virtual, the destructor also should be virtual.

# Virtual Copy Constructors

As previously stated, no constructor can be virtual. Nonetheless, there are times when your program desperately needs to pass in a pointer to a base object and have a copy of the correct derived object that is created. A common solution to this problem is to create a clone member function in the base class and to make it virtual. A clone function creates a new copy of the current object and returns that object.

Because each derived class overrides the clone function, a copy of the derived class is created. The Mammal program (Listing 17.4) shows how this is used.

# LISTING 17.4 The Full Text of Mammal1.cpp

```
1: #include <iostream>
2:
3: class Mammal
4: {
5: public:
6:   Mammal():age(1) { std::cout << "Mammal constructor ...\n"; }
7:   virtual ~Mammal() { std::cout << "Mammal destructor ...\n"; }
8:   Mammal (const Mammal &rhs);
9:   virtual void speak() const { std::cout << "Mammal speak!\n"; }
10:  virtual Mammal* clone() { return new Mammal(*this); }
11:  int getAge() const { return age; }
12:
```