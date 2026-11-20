```
using namespace System;

int main(array<System::String ^> ^args)
{
    array<IContainer^>^ containers = { gnew Box(2.0, 3.0, 4.0),
                                       gnew GlassBox(2.0, 3.0, 4.0),
                                       gnew Box(4.0, 5.0, 6.0),
                                       gnew GlassBox(4.0, 5.0, 6.0)
                                     };

    Console::WriteLine(L"The array of containers have the following volumes:");
    for each(IContainer^ container in containers)
        container->ShowVolume();    // Output the volume of a box

    Console::WriteLine(L"\nNow pushing the containers on the stack...");

    Stack^ stack = gcnew Stack;    // Create the stack
    for each(IContainer^ container in containers)
        stack->Push(container);

    Console::WriteLine();
    L"Popping the containers off the stack presents them in reverse order:";
    Object^ item;
    while((item = stack->Pop()) != nullptr)
        safe_cast<IContainer^>(item)->ShowVolume();

    Console::WriteLine();
    return 0;
}
```

code snippet Ex9_15.cpp

This example produces the following output:

```
The array of containers have the following volumes:
CBox usable volume is 24
CBox usable volume is 20.4
CBox usable volume is 120
CBox usable volume is 102

Now pushing the containers on the stack...
Popping the containers off the stack presents them in reverse order:
CBox usable volume is 102
CBox usable volume is 120
CBox usable volume is 20.4
CBox usable volume is 24
```

# How It Works

You create an array of elements of type IContainer^ and initialize the elements with the addresses of Box and GlassBox objects:

```
array<IContainer^>^ containers = { gnew Box(2.0, 3.0, 4.0),
```