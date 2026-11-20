```
CBox usable volume is 102
CBox usable volume is 120
CBox usable volume is 20.4
CBox usable volume is 24
Now pushing integers onto the stack:
2 4 6 8 10 12
Popping integers off the stack produces:
12 10 8 6 4 2
```

# How It Works

The stack to store Box object handles is defined in the statement:

```
Stack<Box^>^ stack = gcnew Stack<Box^>; // Create the stack
```

The type parameter is Box^ so the stack stores handles to Box objects or handles to GlassBox objects. The code to push objects onto the stack and to pop them off again is exactly the same as in Ex_14, and the output is the same, too. The difference here is that you could not push an object onto the stack if the type did not have Box as a direct or indirect base class, so the generic type guarantees that all the objects are Box objects.

Storing integers now requires a new Stack<> object:

```
Stack<int>^ numbers = gcnew Stack<int>; // Create the stack
```

The original version used the same non-generic Stack object to store Box object references and integers, thus demonstrating how type safety was completely lacking in the operation of the stack. Here, you specify the type argument for the generic class as the value type int, so only objects of this type are accepted by the Push() function.

The loops that pop objects off the stack demonstrate that returning T() in the Pop() function does indeed return 0 for type int and nullptr for the handle type Box^.

# Generic Interface Classes

You can define generic interfaces in the same way as you define generic reference classes, and a generic reference class can be defined in terms of a generic interface. To show how this works, you can define a generic interface that can be implemented by the generic class, Stack<>. Here's a definition for a generic interface:

```
// Interface for stack operations
generic<typename T> public interface class IStack
{
   void Push(T obj); // Push an item onto the stack
   T Pop();          // Pop an item off the stack
};
```