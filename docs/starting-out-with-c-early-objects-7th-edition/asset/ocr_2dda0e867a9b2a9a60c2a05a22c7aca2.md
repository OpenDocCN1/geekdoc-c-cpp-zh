# Constant Reference Parameters

In Program 7.9 part: the InventoryItem object was passed by value to the showValues function. However, passing an object by value requires making a copy of all of the object's members. This can slow down a program's execution time, particularly if it has many members. When an object is passed by reference, on the other hand, no copy of the object is made. Instead, the function gains access to the original object. For this reason it is generally preferable to pass objects by reference.

There is a disadvantage to passing an object by reference, however. Because the function has access to the original object, it can call its mutator functions and alter its member data. This is why we normally do not pass variables by reference when we want to safeguard their contents. Luckily, there is a solution. To prevent an object from being altered when it is passed as an argument without having to make a copy, it can be passed as a constant reference. This means that a reference to the original object is passed to the function, but it cannot call any mutator functions or change any of the object's member data. It can only call accessor member functions that have themselves been designated as constant functions.

To declare a parameter to be a constant reference parameter, the key word const must be placed in the parameter list of both the function prototype and function header. Here is what the function prototype and header of the showValues function from Program 7.9 would look like, modified to use a constant reference parameter:

```
// showValues (const InventoryItem&)
void showValues (const InventoryItem& item)
// Function header
```

Now the showValues function can only call