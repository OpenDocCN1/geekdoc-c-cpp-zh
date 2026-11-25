# LISTING 13.2 Continued

```
56: {
57: std::cout << "Function Two. Returning ...\n";
58: std::cout << " Frisky is now " << theCat->GetAge();
59: std::cout << " years old \n";
60: // theCat->SetAge(8); const!
61: return theCat;
62: }
```

Here's the output:

Making a cat...
Simple Cat Constructor...
Frisky is 1 years old
Frisky is 5 years old
Calling FunctionTwo...
Function Two Returning...
Frisky is now 5 years old
Frisky is 5 years old
Simple Cat Destructor...
Simple Cat Destructor...

SimpleCat has added two accessor functions: GetAge() on line 10, which is a const function, and SetAge() on line 11, which is not. It has also added the member variable itsAge on line 14.

The constructor, copy constructor, and destructor are still defined to display their messages. The copy constructor is never called, however, because the object is passed by reference and no copies are made. On line 39, an object is created, and its default age is printed on lines 40 and 41.

On line 43, itsAge is set using the accessor SetAge(), and the result is displayed on lines 43 and 44. FunctionOne() is not used in this program, but FunctionTwo() is called.

FunctionTwo() has changed slightly; the parameter and return value are now declared, on lines 33 and 34, to take a constant pointer to a constant object and to return a constant pointer to a constant object.

Because the parameter and return value are still passed by reference, no copies are made, and the copy constructor is not called. The pointer in FunctionTwo(), however, is now constant and, therefore, cannot call the non-const member function, SetAge(). If the call to SetAge() on line 60 were not commented out, the program would not compile.

Note that the object created in main() is not constant, and Frisky can call SetAge(). The address of this nonconstant object is passed to FunctionTwo(), but because the FunctionTwo() declaration declares the pointer to be a constant pointer, the object is treated as if it were constant.