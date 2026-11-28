# # Passing Objects to Functions

# **CONCEPT:** Class objects may be passed as arguments to functions.

In Chapter 6 you learned how to use variables as function arguments. Class objects can also be passed as arguments to functions. For example, the following function has a parameter that receives a Rectangle object.

```
void displayRectangle(Rectangle r)
{
    cout << "Length = " << r.getLength() << endl;
    cout << "Width = " << r.getWidth() << endl;
    cout << "Area = " << r.calcArea() << endl;
}
```

The following lines of code create a Rectangle object with length 15 and width 10, and then pass it to the displayRectangle function.

```
Rectangle box(15, 10);
displayRectangle(box);
```

Assuming the Rectangle class includes the member functions used in this example, the displayRectangle function will output the following information:

```
Length = 15
Width = 10
Area = 150
```

As with regular variables, objects can be passed to functions by value or by reference. In the Rectangle example, box is passed to the displayRectangle function by value. This means that displayRectangle receives a copy of box. If displayRectangle called any Rectangle class mutator functions, they would only change the copy of box, not the original. If a function needs to store or change data in an object's member variables, the object must be passed to it by reference.

Program 7-9 illustrates this. It has two functions that receive an InventoryItem object. The object is passed to storeValues by reference because this function needs to call a class mutator function that stores new values into the object. The object is passed to showValues by value because this function only needs to use accessor functions that retrieve and use values stored in the object's data members. Notice in Program 7-9 that the InventoryItem class declaration appears before the prototype for the storeValues and showValues functions. This is important. Because both functions have an InventoryItem object as a parameter, the compiler must know what an InventoryItem is before it encounters anything that refers to it. Otherwise an error will occur.