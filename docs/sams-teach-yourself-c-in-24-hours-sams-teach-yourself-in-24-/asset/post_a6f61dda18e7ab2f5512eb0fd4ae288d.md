
Q. Why use pointers if references are easier?
A. References cannot be NULL, and they cannot be reassigned. Pointers offer greater flexibility but are slightly more difficult to use.

Q. Is it true that a species went extinct at Disney World?
A. The Discovery Island nature preserve at Disney World in Orlando, FL, was the last home of the Dusky Seaside Sparrow, a non-migratory bird whose primary habitat was Florida's Merritt Island and the St. Johns River.

The spraying of the pesticide DDT, intentional flooding to control mosquitoes and highway construction all devastated the bird's habitat, reducing its population over the second half of the 20th century. By 1979, only six of the sparrows were known to exist—and all of them were males.

The last four sparrows were taken to Disney's nature preserve for a cross-breeding program with Scott's Seaside Sparrows, but it was not successful.

The species was declared extinct in 1990.

## Workshop

Now that you've had the chance to see references in action, you can answer a few questions and complete a couple of exercises to check your knowledge.

## Quiz

- 1. What is a reference?
  - A. An alias
  - B. A synonym
  - C. Both a and b

- 2. What operator is used to create a reference?
  - A. ->
  - B. &
  - C. *

- 3. What is the default mechanism for passing variables to a called function in C++? What are some of the techniques to override that mechanism?
  - A. Pass by value
  - B. Pass by reference
  - C. Pass the salad

## Answers

- 1. C. A reference is an alias or synonym for another variable or object.

- 2. B. The ampersand (&) is used when declaring a reference. References must be initialized when declared. You cannot have a null reference like you can with pointers.

- 3. A. Pass by value, where a copy of the variable is passed to the function, not the original—which prevents the function from changing the original value. Pointers are one way to get around pass by value since the address of the original value is passed. References are another since the alias for the original variable is passed.

## Activities

- 1. Modify the ReturnPointer program to use references rather than pointers.

- 2. Rewrite the ReferenceSwap program to swap three numbers.

To see solutions to these activities, visit this book's website at http://cplusplus.cadenhead.org.

## HOUR 13

### Developing Advanced References and Pointers

#### What You'll Learn in This Hour:

- How to use pass by reference to make your programs more efficient
- How to decide when to use references and when to use pointers
- How to avoid memory problems when using pointers
- How to avoid the pitfalls of using references

### Passing by Reference for Efficiency

Each time you pass an object into a function by value, a copy of the object is made. Each time you return an object from a function by value, another copy is made.

With larger, user-created objects, the cost of these copies is substantial. You'll use more memory than you need to, and your program will run more slowly.

The size of a user-created object on the stack is the sum of each of its member variables. These, in turn, can each become user-created objects. Passing such a massive structure by copying it onto the stack can be expensive in terms of performance and memory consumption.

There is another cost, too. With the classes you create, each of these temporary copies is created when the compiler calls a special constructor: the copy constructor.

In Hour 14, "Calling Advanced Functions," you learn how copy constructors work and how you can make your own. For now, it is enough to know that the copy constructor is called each time a temporary copy of the object is put on the stack. When the temporary object is destroyed, which happens when the function returns, the object's destructor is called. If an object is returned by value, a copy of that object must also be made and destroyed.

With large objects, these constructor and destructor calls can be expensive in speed and use of memory. To illustrate this idea, the ObjectRef program in Listing 13.1 creates a stripped-down, user-created object: SimpleCat. A real object would be larger and more expensive, but this is sufficient to show how often the copy constructor and destructor are called.

The program creates the SimpleCat object and then calls two functions. The first function receives the SimpleCat by value and then returns it by value. The second one takes its argument by reference, meaning it receives a pointer to the object, rather than the object itself, and returns a pointer to the object.

Passing by reference avoids creating the copy and calling the copy constructor, and is therefore generally more efficient. On the other hand, it also passes the object itself, and thus exposes that object to change in the called function.

### LISTING 13.1 The Full Text of ObjectRef.cpp

```cpp
#include <iostream>

class SimpleCat
{
  public:
    SimpleCat();          // constructor
    SimpleCat(SimpleCat&); // copy constructor
    ~SimpleCat();         // destructor
};

SimpleCat::SimpleCat()
{
  {
    std::cout << " Simple Cat Constructor ...\n";
  }
  SimpleCat::SimpleCat(SimpleCat&)
  {
    std::cout << " Simple Cat Copy Constructor ...\n";
  }
  SimpleCat::~SimpleCat()
  {
    std::cout << " Simple Cat Destructor ...\n";
  }

  SimpleCat FunctionOne(SimpleCat theCat);
  SimpleCat FunctionTwo(SimpleCat *theCat);

  int main()
  {
    std::cout << " Making a cat ...\n";
    SimpleCat Frisky;
    std::cout << "Calling FunctionOne ...\n";
    FunctionOne(Frisky);
    std::cout << "Calling FunctionTwo ...\n";
    FunctionTwo(&Frisky);
    return 0;
  }
}

// FunctionOne, passes by value
SimpleCat FunctionOne(SimpleCat theCat)
{
std::cout << "Function One. Returning ...\n";
return theCat;
}

// functionTwo, passes by reference
SimpleCat* FunctionTwo (SimpleCat *theCat)
{
std::cout << "Function Two. Returning ...\n";
return theCat;
}
```

The following output is displayed:

```
Making a cat ...
Simple Cat Constructor ...
Calling FunctionOne ...
Simple Cat Copy Constructor ...
Function One. Returning ...
Simple Cat Copy Constructor ...
Simple Cat Destructor ...
Simple Cat Destructor ...
Calling FunctionTwo ...
Function Two. Returning ...
Simple Cat Destructor ...
```

> The line numbers shown here do not display. They are added to aid in the analysis in the text only.

A very simplified SimpleCat class is declared on lines 3-9. The constructor, copy constructor, and destructor all print an informative message so that you can tell when they've been called.

On line 31, main() prints out a message; you can see it on output line 1. On line 32, a SimpleCat object is instantiated. This causes the constructor to be called, and the output from the constructor is shown on output line 2.

On line 33, main() reports that it is calling FunctionOne(), which creates output line 3. Because FunctionOne() is called passing the SimpleCat object by value, a copy of the SimpleCat object is made on the stack as an object local to the called function. This causes the copy constructor to be called, which creates output line 4.

Program execution jumps to line 43 in the called function, which prints an informative message (output line 5). The function then returns, returning the SimpleCat object by value. This creates yet another copy of the object, calling the copy constructor and producing line 6.

The return value from FunctionOne() is not assigned to any object, so the temporary object created for the return is thrown away, calling the destructor, which produces output line 7. Because FunctionOne() has ended, its local copy goes out of scope and is destroyed, calling the destructor and producing line 8.

Program execution returns to main(), and FunctionTwo() is called, but the parameter is passed by reference. No copy is produced, so there's no output. FunctionTwo() prints the message that appears as output line 10 and then returns the SimpleCat object, again by reference, and so again produces no calls to the constructor or destructor.

Finally, the program ends and Frisky goes out of scope, causing one final call to the destructor and printing output line 11.

The call to FunctionOne(), because it passed the cat by value, produced two calls to the copy constructor and two to the destructor, although the call to FunctionTwo() produced none.

### Passing a const Pointer

Though passing a pointer to FunctionTwo() is more efficient, it is dangerous. FunctionTwo() is not supposed to change the SimpleCat object it is passed, yet it is given the address of the SimpleCat. This exposes the object to impermissible change and defeats the protection offered in passing by value.

Passing by value is like giving a museum a photograph of your masterpiece rather than the real thing. If vandals mark it up, no harm occurs to the original. Passing by reference is like sending your home address to the museum and inviting guests to come over and look at the real thing.

If you want to provide the security of pass by value and the efficiency of pass by reference, the solution is to pass a const pointer to SimpleCat. Doing so prevents calling any non-const member function on SimpleCat, and thus protects the object from change. The ConstPasser program in Listing 13.2 demonstrates this idea.
