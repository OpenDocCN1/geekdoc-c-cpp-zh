a member variable, they use a default value if the data passed to them is not acceptable.

# # Avoiding State Data

In the Rectangle class, the getLength and getWidth member functions return the values stored in the length and width member variables, but the getArea member function does not return the area of a rectangle. Your program might wonder why the area of the rectangle is not also stored in a member variable. The area is not stored because it could potentially become stale. When the value of an item is dependent on other data and that item is not updated whenever the other data is changed, it is said that the item has become stale. The area of the rectangle were stored in a member variable, its value would become incorrect as soon as either the length or width member variables changed.

When designing a class, you should normally not use a member variable to store a calculated value that could potentially become stale. Instead, provide a member function that calculates the value, using the most current data, and then returns the result of the calculation.

# # More on Inline Functions

When designing a class, you will need to decide which member functions to write as inline functions within the class declaration and which ones to define outside the class. Inline functions are handled completely differently by the compiler than regular functions are. An understanding of this difference may help you decide which to use when.

A lot goes on behind the scenes each time a regular function is called. A number of special items, such as the address to return to when the