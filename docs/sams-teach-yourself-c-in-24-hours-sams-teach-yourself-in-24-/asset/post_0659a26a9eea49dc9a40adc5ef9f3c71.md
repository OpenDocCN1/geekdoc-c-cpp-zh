
This leads to a disaster when either Tricycle object goes out of scope. That object's destructor is called and attempts to clean up the allocated memory.

![](img/e7bbad32a33e10911531153662a0ffc4_211_0.png)

### FIGURE 14.1 Using the default copy constructor.

The other object is still pointing to that memory, however. If it tries to access that memory, the program crashes.

The solution to this problem is to define your own copy constructor and allocate memory properly in the copy. Creating a deep copy allows you to copy the existing values into new memory. The DeepCopy program in Listing 14.3 illustrates how to do this.

### LISTING 14.3 The Full Text of DeepCopy.cpp

```
1: #include <iostream>
2:
3: class Tricycle
4: {
5: public:
6:   Tricycle();            // default constructor
7:   Tricycle(const Tricycle&); // copy constructor
8:   ~Tricycle();
9:   int getSpeed() const { return *speed; }
10: void setSpeed(int newSpeed) { *speed = newSpeed; }
11: void pedal();
12: void brake();
13:
14: private:
15:   int *speed;
16: };
17:
18: Tricycle::Tricycle()
19: {
20:   speed = new int;
21:   *speed = 5;
22: }
23:
24: Tricycle::Tricycle(const Tricycle& rhs)
25: {
26:     speed = new int;
27:     *speed = rhs.getSpeed();
28: }
29:
30: Tricycle::~Tricycle()
31: {
32:     delete speed;
33:     speed = NULL;
34: }
35:
36: void Tricycle::pedal()
37: {
38:     setSpeed(*speed + 1);
39:     std::cout << " \nPedaling " << getSpeed() << " mph\n";
40: }
41:
42: void Tricycle::brake()
43: {
44:     setSpeed(*speed - 1);
45:     std::cout << " \nPedaling " << getSpeed() << " mph\n";
46: }
47:
48: int main()
49: {
50:     std::cout << "Creating trike named wichita ...\n";
51:     Tricycle wichita(5);
52:     wichita.pedal();
53:     std::cout << "\nCreating trike named dallas ...\n";
54:     Tricycle dallas(wichita);
55:     std::cout << "\nwichita's speed: " << wichita.getSpeed() << "\n";
56:     std::cout << "\ndallas's speed: " << dallas.getSpeed() << "\n";
57:     std::cout << "\nsetting wichita to 10 ...\n";
58:     wichita.setSpeed(10);
59:     std::cout << "\nwichita's speed: " << wichita.getSpeed() << "\n";
60:     std::cout << "\ndallas's speed: " << dallas.getSpeed() << "\n";
61: }
```

This program creates two Tricycle objects and takes them for a ride:

Creating trike named wichita ...
Pedaling 6 mph
Creating trike named dallas ...
wichita's speed: 6
setting wichita to 10 ...
wichita's speed: 10
dallas's speed: 6

On lines 3-16, the Tricycle class is declared. A default constructor (line 6) and copy constructor (line 7) are declared for the class.

On line 15, the speed member variable is declared as a pointer to an integer. (Typically, there is little reason for a class to store int member variables as pointers, but this helps illustrate how to manage member variables on the heap.)

The default constructor on lines 24-28 allocates room on the heap for an int variable and assigns a value to it.

The copy constructor begins on line 24. The parameter's name is rhs, which stands for right-hand side and is a common naming convention for the parameter of a copy constructor.

Memory is allocated on the heap (line 26) and the value at the new memory location is assigned the value of the speed variable from the existing Tricycle (line 27).

The parameter rhs is a Tricycle passed into the copy constructor as a constant reference. The member function rhs.getSpeed() returns the value stored in the memory pointed to by rhs's member variable speed. As a Tricycle object, rhs has all the member variables of any other Tricycle.

![](img/e7bbad32a33e10911531153662a0ffc4_213_0.png)

### FIGURE 14.2 An illustration of deep copying.

Figure 14.2 diagrams what is happening here. The values pointed to by the existing Tricycle are copied to the memory allocated for the new Tricycle.

On line 50, a Tricycle is created called wichita. The trike's pedal() function is called, which increases the speed by 1 and displays the new speed. On line 53, a new Tricycle is created called dallas using the copy constructor and passing in wichita. Had wichita been passed as a parameter to a function, this same call to the copy constructor would have been made by the compiler.

On lines 54-55, the current speed of both Tricycles is displayed. This verifies that a copy was made because dallas has the same speed as wichita, 6, not the default speed of 5. On line 57, wichita's speed is set to 10, and the speeds of both objects are displayed again. This time dallas has a speed of 10, while wichita remains 6, demonstrating that they are stored in separate areas of memory.

When the Tricycle objects fall out of scope, their destructors are automatically invoked. The implementation of the Tricycle destructor is shown on lines 30-34. delete is called on the pointer and for safety it is reassigned to NULL.

## Summary

During this hour, you learned how to achieve more control over the creation and destruction of objects in C++.

Constructors, like functions, can be overloaded. The number and type of parameter to the constructor enables the compiler to determine which one should be called by users of the class.

A constructor may have default values just like member functions and ordinary functions.

When an object is copied, all member variables are copied by the default copy constructor. This creates problems when member variables are pointers to objects on the heap. Both the original object and the copy point to the same object. When one object goes out of scope and is destroyed, the other still has an active pointer to that object. Any attempt to use that pointer results in a crash of the program.

This problem can be fixed by writing your own copy constructor for a class. The constructor takes one parameter, the original object that will be copied. In the constructor, care can be taken so that the pointer uses new heap memory.

## Q&A

Q. Why would you ever use default values when you can overload a function?

A. Because it's easier to maintain one function than two and easier to understand a function with default parameters than to study the bodies of two functions. Furthermore, updating one of the functions and neglecting to update the second is a common source of bugs.

Q. Given the problems with overloaded methods, why not always use default values instead?

A. Overloaded methods supply capabilities not available with default variables, such as varying the list of parameters by type rather than just by number.

Q. When writing a class constructor, how do you decide what to put in the initialization and what to put in the body of the constructor?

A. A simple rule of thumb is to do as much as possible in the initialization phase and initialize all member variables there. Some things such as computations and std::cout statements must be in the body of the constructor.

Q. Can an overloaded method have a default parameter?

A. Yes. There is no reason not to combine these powerful features. One or more of the overloaded methods can have their own default values, following the normal rules for default variables in any method.

Q. Why is horseradish hot?

A. Horseradish, a root native to Russia and Hungary that belongs to the mustard family, contains a mustard-like oil called isothiocyanate that brings tears to your eyes, pain to your nose, and tastes extremely spicy. This only happens when the cells of the horseradish are crushed. Vinegar stops this reaction and stabilizes the flavor.

Both the fumes and the heat deteriorate rapidly upon exposure to the air, so horseradish freshly diced has the maximum capacity to inflict culinary suffering. As it gets older, it loses both taste and bite.

The smell of wasabi, also called Japanese horseradish, is so sharply painful that it has been used in experimental smoke detectors for the deaf.

## Workshop

For the past hour, you have worked some more with member functions. You should answer a few questions and complete a couple of exercises to reinforce your knowledge of the topic.
