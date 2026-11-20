

```cpp
public delegate void UBHandler(ThisClass^, int value);

int main(array<System::String ^> ^args)
{
    array<ThisClass^>^ things = { gcnew ThisClass(5.0), gcnew ThisClass(10.0),
                                  gcnew ThisClass(15.0), gcnew ThisClass(20.0),
                                  gcnew ThisClass(25.0)
                                };

    UBHandler^ ubh = gcnew UBHandler(&ThisClass::Sum); // Create a delegate object

    // Call the delegate for each things array element
    for each(ThisClass^ thing in things)
        ubh(thing, 3);

    ubh += gcnew UBHandler(&ThisClass::Product); // Add a function to the delegate

    // Call the new delegate for each things array element
    for each(ThisClass^ thing in things)
        ubh(thing, 2);

    return 0;
}
```

```
Sum result = 8
Sum result = 13
Sum result = 18
Sum result = 23
Sum result = 28
product result = 7
Sum result = 10
product result = 12
product result = 20
Sum result = 17
product result = 24
Sum result = 22
product result = 30
product result = 35
product result = 40
Sum result = 27
product result = 50
```

## How It Works

The UBHandler delegate type is declared by the following statement:

```cpp
public delegate void UBHandler(ThisClass^, int value);
```

UBHandler delegate objects are unbound delegates that can call instance functions for objects of type ThisClass, as long as they have a single parameter of type int and a return type of void.

The ThisClass class definition in the example is the same as you saw in the previous section. It has two instance functions — Sum() and Product() — that have a parameter type of int and a return type of void, so either or both may be called by a delegate of type UBHandler.

You create an array of handles to ThisClass objects in main() with the statement:

```cpp
array<ThisClass^>^ things = { gcnew ThisClass(5.0), gcnew ThisClass(10.0),
                              gcnew ThisClass(15.0), gcnew ThisClass(20.0),
                              gcnew ThisClass(25.0)
                            };
```

The five objects in the initialization list each encapsulate a different value of type double, so for Sum() and Product() function calls, the object involved will be easy to identify in the output.

You create a delegate object with the statement:

```cpp
UBHandler^ ubh = gcnew UBHandler(&ThisClass::Sum); // Create a delegate object
```

Invoking the delegate object referenced by the handle ubh calls the Sum() function for any object of type ThisClass, and you do this for each object in the things array:

```cpp
for each(ThisClass^ thing in things)
```

```cpp
ubh(thing, 3);
```

The for each loop iterates over each element in the things array, so, in the loop body, you call the delegate with an element from the array as the first argument. This causes the Sum() function to be called for the thing object with an argument of 3. Thus, this loop produces the first five output lines.

Next, you create a new delegate:

```cpp
ubh += gcnew UBHandler(&ThisClass::Product); // Add a function to the delegate
```

This statement creates a new UBHandler delegate that points to the Product() function and combines this with the existing delegate referenced by ubh. The result is another delegate that has pointers to both the Sum() and Product() functions in its invocation list.

The last call calls the ubh delegate for each element in the things array with the argument value 2. The result will be that both Sum() and Product() will be called for each ThisClass object with the argument value 2, so the loop produces the next ten lines of output.

Although you have used unbound delegates in a very simple way here, they provide immense flexibility in your programs. You could pass an unbound delegate as an argument to a function, for example, to enable the same function to call different combinations of instance functions at different times so the delegate becomes a kind of function selector. The sequence in which functions are called by a delegate is the sequence that they appear in the invocation list, so a delegate provides you with the means of controlling the sequence in which functions are called.

## Creating Events

As I said earlier, the signaling of an event involves a delegate, and the delegate contains pointers to the functions that are to be called when the event occurs. Most of the events you work with in your programs are events associated with controls such as buttons or menu items, and these events arise from user interactions with your program, but you can also define and trigger events in your own program code.

An event is a member of a reference class that you define using the event keyword and a delegate class name:

```cpp
public delegate void DoorHandler(String^ str);

// Class with an event member
public ref class Door
{
public:
    // An event that will call functions associated
    // with an DoorHandler delegate object
    event DoorHandler^ Knock;

    // Function to trigger events
    void TriggerEvents()
    {
        Knock("Fred");
        Knock("Jane");
    }
};
```

The Door class has an event member with the name Knock that corresponds to a delegate of type DoorHandler. Knock is an instance member of the class here, but you can specify an event as a static class member using the static keyword. You can also declare an event to be virtual. When a Knock event is triggered, it can call functions with the parameter list and return type that are specified by the DoorHandler delegate.

The Door class also has a public function, TriggerEvents(), that triggers two Knock events, each with different arguments. The arguments are passed to the functions that have been registered to receive notification of the Knock event. As you see, triggering an event is essentially the same as calling a delegate.

You could define a class that might handle Knock events like this:

```cpp
public ref class AnswerDoor
{
public:
    void ImIn(String^ name)
    {
        Console::WriteLine(L"Come in {0}, it's open.", name);
    }

    void ImOut(String^ name)
    {
        Console::WriteLine(L"Go away {0}, I'm out.", name);
    }
};
```

The AnswerDoor class has two public function members that potentially could handle a Knock event, because they both have the parameter list and return type identified in the declaration of the DoorHandler delegate.

Before you can register functions that are to receive notifications of Knock events, you need to create a Door object. You can create a Door object like this:

```cpp
Door^ door = gcnew Door;
```

Now, you can register a function to receive notification of the Knock event in the door object like this:

```cpp
AnswerDoor^ answer = gcnew AnswerDoor;
door->Knock += gcnew DoorHandler(answer, &AnswerDoor::ImIn);
```

The first statement creates an object of type AnswerDoor — you need this because the ImIn() and ImOut() functions are not static class members. You then add an instance of the DoorHandler delegate type to the Knock member of class Door. This exactly parallels the process of adding function pointers to a delegate, and you could add further handler functions to be called when a Knock event is triggered in the same way. We can see it operating in an example.

## TRY IT OUT Handling Events

This example uses the classes from the preceding section to define, trigger, and handle events:

![](img/cd2ccde59e96c04ece6f9813fb59cffa_664_0.png)

```cpp
// Ex9_19.cpp : main project file.
// Defining, triggering and handling events.
#include "stdafx.h"

using namespace System;

public delegate void DoorHandler(String^ str);

// Class with an event member
public ref class Door
{
public:
    // An event that will call functions associated
    // with a DoorHandler delegate object
    event DoorHandler^ Knock;

    // Function to trigger events
    void TriggerEvents()
    {
        Knock(L"Fred");
        Knock(L"Jane");
    }
};

// Class defining handler functions for Knock events
public ref class AnswerDoor
{
public:
    void ImIn(String^ name)
    {
        Console::WriteLine(L"Come in {0}, it's open.", name);
    }

    void ImOut(String^ name)
    {
        Console::WriteLine(L"Go away {0}, I'm out.", name);
    }
};

int main(array<System::String ^> ^args)
{
    Door^ door = gcnew Door;
    AnswerDoor^ answer = gcnew AnswerDoor;

    // Add handler for Knock event member of door
    door->Knock += gcnew DoorHandler(answer, &AnswerDoor::ImIn);

    door->TriggerEvents();    // Trigger Knock events

    // Change the way a Knock is dealt with
    door->Knock -= gcnew DoorHandler(answer, &AnswerDoor::ImIn);
    door->Knock += gcnew DoorHandler(answer, &AnswerDoor::ImOut);
    door->TriggerEvents();    // Trigger Knock events

    return 0;
}
```

```
Come in Fred, it's open.
Come in Jane, it's open.
Go away Fred, I'm out.
Go away Jane, I'm out.
```

## How It Works

You first create two objects in main():

```cpp
Door^ door = gcnew Door;
AnswerDoor^ answer = gcnew AnswerDoor;
```

The door object has an event member, Knock, and the answer object has member functions that can be registered to be called for Knock events.

The next statement registers the ImIn() member of the answer object to receive notification of Knock events for the door object:

```cpp
door->Knock += gcnew DoorHandler(answer, &AnswerDoor::ImIn);
```

