
```cpp
cout << "Now pushing the boxes on the stack..."
cout << endl;
CStack* pStack = new CStack; // Create the stack
for (int i = 0 ; i < nBoxes ; i++)
   pStack->Push(pBoxes[i]);

cout << "Popping the boxes off the stack presents them in reverse order:";
CBox* pTemp(nullptr);
while (pTemp = pStack->Pop())
   pTemp->ShowVolume();

cout << endl;
delete pStack;
for (int i = 0 ; i < nBoxes ; ++i)
   delete pBoxes[i];

return 0;
}
```

```
The array of boxes have the following volumes:
CBox usable volume is 24
CBox usable volume is 20.4
CBox usable volume is 120
CBox usable volume is 102

Now pushing the boxes on the stack...
Popping the boxes off the stack presents them in reverse order:
CBox usable volume is 102
CBox usable volume is 120
CBox usable volume is 20.4
CBox usable volume is 24
```

### How It Works

You create an array of pointers to CBox objects so each element in the array can store the address of a CBox object or an address of any type that is derived from CBox. The array is initialized with the addresses of four objects created on the heap.

```cpp
CBox* pBoxes[] = { new CBox(2.0, 3.0, 4.0),
                   new CGlassBox(2.0, 3.0, 4.0),
                   new CBox(4.0, 5.0, 6.0),
                   new CGlassBox(4.0, 5.0, 6.0)
                 };
```

The objects are two CBox objects and two CGlassBox objects with the same dimensions as the CBox objects.

After calculating the number of elements in the pBoxes array and listing the volumes of the four objects, you create a CStack object and push the objects onto the stack in a for loop:

```cpp
CStack* pStack = new CStack; // Create the stack
for (int i = 0 ; i < nBoxes ; i++)
   pStack->Push(pBoxes[i]);
```

Each element in the pBoxes array is pushed onto the stack by passing the array element as the argument to the Push() function for the CStack object. This results in the first element from the array being at the bottom of the stack, and the last element at the top.

You pop the objects off the stack in a while loop:

```cpp
CBox* pTemp = nullptr;
while (pTemp = pStack->Pop())
   pTemp->ShowVolume();
```

The Pop() function returns the address of the element at the top of the stack, and you use this to call the ShowVolume() function for the object. The loop ends when the Pop() function returns null. Because the last element was at the top of the stack, the loop lists the volumes of the objects in reverse order. From the output, you can see that the CStack class does, indeed, implement a stack using a nested struct to define the items to be stored in the stack.

## C++/CLI PROGRAMMING

All C++/CLI classes, including classes that you define, are derived classes by default. This is because both value classes and reference classes have a standard class, System::Object, as a base class. This means that both value classes and reference classes inherit from the System::Object class and, therefore, have the capabilities of the System::Object class in common. Because the ToString() function is defined as a virtual function in System::Object class, you can override it in your own classes and have the function called polymorphically when required. This is what you have been doing in previous chapters when you defined the ToString() function in a class.

Because System::Object is a base class for all C++/CLI classes, the handle type System::Object^ fulfils a similar role to the void* type in native C++, in that it can be used to reference any type of object.

### Boxing and Unboxing

The System::Object base class for all value class types is also responsible for enabling the boxing and unboxing of values of the fundamental types. Boxing a value type instance converts it to an object on the garbage-collected heap, so it will carry full type information along with the basic value. Unboxing is the reverse of boxing. The boxing/unboxing capability means that values of the fundamental types can behave as objects, but can participate in numerical operations without carrying the overhead of being objects. Values of the fundamental types are stored on the stack just as values for the purposes of normal operations and are only converted to an object on the heap that is referenced by a handle of type System::Object^ when they need to behave as objects. For example, if you pass an unboxed value to a function with a parameter that is an appropriate value class type, the compiler will arrange for the value to be converted to an object on the heap; this is achieved by creating a new object on the heap containing the value. Thus, you get implicit boxing and the argument value will be boxed automatically.

Of course, explicit boxing is also possible. You can force a value to be boxed by assigning it to a variable of type Object^. For example:

```cpp
double value = 3.14159265;
Object^ boxedValue = value;
```

The second statement forces the boxing of value, and the boxed representation is referenced by the handle boxedValue.

You can also force boxing of a value using gcnew to create a boxed value on the garbage-collected heap, for example:

```cpp
long^ number = gcnew long(9999999L);
```

This statement implicitly boxes the value 9999999L and stores it on the heap in a location referenced by the handle number.

You can unbox a value type using the dereference operator, for example:

```cpp
Console::WriteLine(*number);
```

The value pointed to by the handle number is unboxed and then passed as a value to the WriteLine() function.

Finally, you can unbox a boxed value using safe_cast:

```cpp
long n = safe_cast<long>(number);
```

This statement unboxes number and stores the value in n. Note that without the safe_cast, this statement will not compile because there is no implicit conversion in this situation.

### Inheritance in C++/CLI Classes

Although value classes always have the System::Object class as a base, you cannot derive a value class from an existing class. To put it another way, when you define a value class, you are not allowed to specify a base class. This implies that polymorphism in value classes is limited to the functions that are defined as virtual in the System::Object class. These are the virtual functions that all value classes inherit from System::Object:

| FUNCTION | DESCRIPTION |
| :--- | :--- |
| String^ ToString() | Returns a String representation of an object, and the implementation in the System::Object class returns the class name as a string. You would typically override this function in your own classes to return a string representation of the value of an object. |
| bool Equals(Object^ obj) | Compares the current object to obj and returns true if they are equal and false otherwise. For reference types, equal, in this case, means referential equality — that is, the objects are one and the same. For value types, equal means that the objects have the same binary representation. Typically, you would override this function in your own classes to return true when the current object is the same value as the argument — in other words, when the fields are equal. |
| int GetHashCode() | Returns an integer that is a hash code for the current object. Hash codes are used as keys to store objects in a collection that stores (key, object) pairs. Objects are subsequently retrieved from such a collection by supplying the key that was used when the object was stored. |

Of course, because System::Object is also a base class for reference classes, you may want to override these functions in reference classes, too. Note that if you override the Equals() function in a class, you must also implement the operator==() function in the class so that it returns the same result as the Equals() function.

You can derive a reference class from an existing reference class in the same way as you define a derived class in native C++. Let's re-implement Ex9_12 as a C++/CLI program as this also demonstrates nested classes in a CLI program. We can start by defining the Container class:

```cpp
// Container.h for Ex9_14
#pragma once
using namespace System;

// Abstract base class for specific containers
ref class Container abstract
{
public:
   // Function for calculating a volume - no content
   // This is defined as an "abstract" virtual function,
   // indicated by the "abstract" keyword
   virtual double Volume() abstract;

   // Function to display a volume
   virtual void ShowVolume()
   {
      Console::WriteLine(L"Volume is 0", Volume());
   }
};
```
