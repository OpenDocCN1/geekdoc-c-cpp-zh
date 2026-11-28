# LISTING 20.9 Continued

```
32: int method;
33: bool fQuit = false;
34:
35: while (fQuit)
36: {
37: std::cout << "(0) Quit (1) Speak (2) Move (3) Eat (4) Growl";
38: std::cout << " (5) Whimper (6) Roll Over (7) Play Dead: ";
39: std::cin >> method;
40: if (method == 0)
41: {
42: fQuit = true;
43: break;
44: }
45: else
46: {
47: pDog = new Dog;
48: (pDog->*dogFunctions[method - 1])();
49: delete pDog;
50: }
51: }
52: return 0;
53: }
```

On lines 3–14, the class Dog is created with seven member functions all sharing the same return type and signature. On line 16, a typedef declares PDF to be a pointer to a member function of Dog that takes no arguments and returns no values, and that is const. This is the signature of the seven member functions of Dog.

On lines 21–29, the array dogFunctions is declared to hold seven such member functions, and it is initialized with the addresses of these functions.

On lines 37–39, the user is prompted to pick a function. Unless the user enters 0 to quit, a new Dog is created on the heap, and the correct function is invoked on the array on line 48.

# Summary

This hour covered several ways to make your functions more powerful.

Static member variables serve as a way to store information about an entire class of objects. They’re also useful as a technique in which objects of the same class can exchange information with each other.

Static member functions provide a place for behavior that fits a class but does not require a specific object of that class to operate on.

Friend functions make it possible for one class to expose its private member variables and functions to another class that would not otherwise have access. Although nor-