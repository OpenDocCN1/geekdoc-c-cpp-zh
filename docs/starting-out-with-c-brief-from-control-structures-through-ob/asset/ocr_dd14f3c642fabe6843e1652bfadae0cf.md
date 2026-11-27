```
// Store 9s in the list and display an asterisk
// each time a 9 is successfully stored.

for (x = 0; x < SIZE; x++)
{
    numbers.setElement(x, 9);
    cout << "* ";
}
cout << endl;

// Display the 9s.
for (x = 0; x < SIZE; x++)
{
    val = numbers.getElement(x);
    cout << val << " ";
}
cout << endl;

// Attempt to store a value outside the list's bounds.
numbers.setElement(50, 9);

// Will this message display?
cout << "Element 50 successfully set.\n";
return 0;
}
```

```
Program Output
* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *
9 9 9 9 9 9 9 9 9 9 9 9 9 9 9 9 9 9 9 9
Error: Invalid subscript
```

# # 13.15 Focus on Object-Oriented Design: The Unified Modeling Language (UML)

> > CONCEPT: The Unified Modeling Language provides a standard method for graphically depicting an object-oriented system.

When designing a class it is often helpful to draw a UML diagram. UML stands for Unified Modeling Language. The UML provides a set of standard diagrams for graphically depicting object-oriented systems. Figure 13-18 shows the general layout of a UML diagram for a class. Notice that the diagram is a box that is divided into three sections. The top section is where you write the name of the class. The middle section holds a list of the class's member variables. The bottom section holds a list of the class's member functions.