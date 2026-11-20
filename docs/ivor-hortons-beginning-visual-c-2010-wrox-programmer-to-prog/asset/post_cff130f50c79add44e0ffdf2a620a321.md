
between them in this context. A type argument replaces T when the generic class type is used; T is replaced by the type argument through the definition of the class, so a major advantage over the original version is that the generic class type is much safer without losing any of its flexibility. The Push() member of the original class accepts any handle, so you could happily push a mix of objects of type MyClass^, String^, or, indeed, any handle type onto the same stack, whereas an instance of the generic type accepts only objects of the type specified as the type argument or objects of a type that have the type argument as a base.

Look at the implementation of the Pop() function. The original version returned nullptr if the top item in the stack was null, but you can't return nullptr for a type parameter because the type argument could be a value type. The solution is to return T(), which is a no-arg constructor call for type T. This results in the equivalent of 0 for a value type and nullptr for a handle.

NOTE You can specify constraints on a generic class type parameter using the where keyword in the same way as you did for generic functions in Chapter 6.

You could create a stack from the Stack<> generic type that stores handles to Box objects like this:

```
Stack<Box^>^ stack = gcnew Stack<Box^>;
```

The type argument Box^ goes between the angled brackets and the statement creates a Stack<Box^> object on the CLR heap. This object allows handles of type Box^ to be pushed onto the stack as well as handles of any type that have Box as a direct or indirect base class. You can try this out with a revised version of Ex9_14.

## TRY IT OUT Using a Generic Class Type

Create a new CLR console program with the name Ex9_21 and then copy the header files Container.h, Box.h, and GlassBox.h from Ex9_14 to the directory for this project. Add these headers to the project by right-clicking Header Files in the Solution Explorer tab and selecting Add -> Existing Item from the context menu. You can then add a new header file, Stack.h, to the project and enter the generic Stack class definition that you saw in the previous section. Don't forget the #pragma once directive at the beginning of the file.

```
// Ex9_21.cpp : main project file.
// Using a nested class to define a stack
#include "stdafx.h"
#include "Box.h" // For Box and Container
#include "GlassBox.h" // For GlassBox (and Box and Container)
#include "Stack.h" // For the generic stack class
using namespace System;
int main(array<System::String ^> ^args)
{
   array<Box^>^ boxes = { gcnew Box(2.0, 3.0, 4.0),
                         gcnew GlassBox(2.0, 3.0, 4.0),
                         gcnew Box(4.0, 5.0, 6.0),
                         gcnew GlassBox(4.0, 5.0, 6.0)
                       };

   Console::WriteLine(L"The array of boxes have the following volumes:");
   for each(Box^ box in boxes)
      box->ShowVolume();            // Output the volume of a box

   Console::WriteLine(L"\nNow pushing the boxes on the stack...");
   Stack<Box^>^ stack = gcnew Stack<Box^>;   // Create the stack
   for each(Box^ box in boxes)
      stack->Push(box);

   Console::WriteLine(
      L"Popping the boxes off the stack presents them in reverse order:");
   Box^ item;
   while( item = stack->Pop() )
      safe_cast<Container^>(item)->ShowVolume();

   // Try the generic Stack type storing integers
   Stack<int>^ numbers = gcnew Stack<int>;     // Create the stack
   Console::WriteLine(L"\nNow pushing integers onto the stack:");
   for( int i = 2 ; i<12 ; i += 2 )
   {
      Console::Write(L"{0,5}", i);
      numbers->Push(i);
   }
   int number;
   Console::WriteLine(L"\n\nPopping integers off the stack produces:");
   while( (number = numbers->Pop()) != 0 )
      Console::Write(L"{0,5}", number);

   Console::WriteLine();
   return 0;
}
```

This example produces the following output:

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

Now pushing integers onto the stack:
2 4 6 8 10 12

Popping integers off the stack produces:
12 10 8 6 4 2
```

## How It Works

The stack to store Box object handles is defined in the statement:

```
Stack<Box^>^ stack = gcnew Stack<Box^>; // Create the stack
```

The type parameter is Box^ so the stack stores handles to Box objects or handles to GlassBox objects. The code to push objects onto the stack and to pop them off again is exactly the same as in Ex9_14, and the output is the same, too. The difference here is that you could not push an object onto the stack if the type did not have Box as a direct or indirect base class, so the generic type guarantees that all the objects are Box objects.

Storing integers now requires a new Stack<> object:

```
Stack<int>^ numbers = gcnew Stack<int>; // Create the stack
```

The original version used the same non-generic Stack object to store Box object references and integers, thus demonstrating how type safety was completely lacking in the operation of the stack. Here, you specify the type argument for the generic class as the value type int, so only objects of this type are accepted by the Push() function.

The loops that pop objects off the stack demonstrate that returning T() in the Pop() function does indeed return 0 for type int and nullptr for the handle type Box^.

## Generic Interface Classes

You can define generic interfaces in the same way as you define generic reference classes, and a generic reference class can be defined in terms of a generic interface. To show how this works, you can define a generic interface that can be implemented by the generic class, Stack<>. Here's a definition for a generic interface:

```
// Interface for stack operations
generic<typename T> public interface class IStack
{
   void Push(T obj); // Push an item onto the stack
   T Pop(); // Pop an item off the stack
};
```

This interface has two functions identifying the push and pop operations for a stack.

The definition of the generic Stack<> class that implements the IStack<> generic interface is:

```
generic<typename T> ref class Stack : IStack<T>
{
private:
// Defines items to store in the stack
ref struct Item
{
   T Obj; // Handle for the object in this item
   Item^ Next; // Handle for next item in the stack or nullptr
};
// Constructor
Item(T obj, Item^ next): Obj(obj), Next(next)
};

Item^ Top; // Handle for item that is at the top

public:
// Push an object onto the stack
virtual void Push(T obj)
{
   Top = gcnew Item(obj, Top); // Create new item and make it the top
}

// Pop an object off the stack
virtual T Pop()
{
   if(!Top) // If the stack is empty
   return T(); // return null equivalent

   T obj = Top->Obj; // Get object from item
   Top = Top->Next; // Make next item the top
   return obj;
}
};
```

The changes from the previous generic Stack<> class definition are shaded. In the first line of the generic class definition, the type parameter, T, is used as the type argument to the interface IStack, so the type argument used for the Stack<> class instance also applies to the interface. The Push() and Pop() functions in the class now have to be specified as virtual because the functions are virtual in the interface. You could add a header file containing the IStack interface to the previous example, and amend the generic Stack<> class definition to the example, and recompile the program to see it operating with a generic interface.

## Generic Collection Classes

A collection class is a class that organizes and stores objects in a particular way; a linked list and a stack are typical examples of collection classes. The System::Collections::Generic namespace contains a wide range of generic collection classes that implement strongly typed collections. The generic collection classes available include the following:
