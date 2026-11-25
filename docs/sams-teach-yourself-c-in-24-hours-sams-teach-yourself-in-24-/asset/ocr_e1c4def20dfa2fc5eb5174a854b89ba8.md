```
36:     << "\n";
37:     std::cout << "Setting Wichita's speed to 6 ...\n";
38:     wichita.setSpeed(6);
39:     Tricycle dallas;
40:     std::cout << "Dallas' speed: " << dallas.getSpeed()
41:         << "\n";
42:     std::cout << "Copying Wichita to Dallas ...\n";
43:     wichita = dallas;
44:     std::cout << "Dallas' speed: " << dallas.getSpeed()
45:         << "\n";
46:     return 0;
47: }
```

Assignment produces this output when run:

Wichita's speed: 5
Setting Wichita's speed to 6 ...
Dallas' speed: 5
Copying Wichita to Dallas ...
Dallas' speed: 5

Listing 15.5 brings back the Tricycle class, omitting the copy constructor and destructor to save room. On line 10, the assignment operator is declared, and on lines 22-30, it is defined.

On line 24, the current object (the Tricycle being assigned to) is tested to see if it is the same as the Tricycle being assigned. This is done by checking whether the address of rhs is the same as the address stored in the this pointer.

The equality operator (==) can be overloaded, as well, enabling you to determine for yourself what it means for your objects to be equal.

> On lines 26-27 the member variable speed is deleted and re-created on the heap. Although this is not strictly necessary, it is good programming practice that avoids memory leaks when working with variable-length objects that do not overload their assignment operators.

# Conversion Operators

What happens when you try to assign a variable of a built-in type, such as int or unsigned short, to an object of a user-defined class? Listing 15.6 brings back the Counter class and attempts to assign a variable of type int to a Counter object.