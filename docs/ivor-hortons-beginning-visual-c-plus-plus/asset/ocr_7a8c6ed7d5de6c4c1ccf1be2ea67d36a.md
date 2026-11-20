```
Console::WriteLine(L"You entered a (0) letter.",
    Char::IsUpper(letter) ? "capital" : "small");
else
Console::WriteLine(L"You did not enter a letter.");
return 0;
```

This simplifies the code considerably. After converting a letter to uppercase, you test the uppercase value to check whether it's between 'A' and 'Z'. If it is, you output a message that depends on the result of the conditional operator expression that forms the second argument to the WriteLine() function. The conditional operator expression evaluates to "capital" if letter is uppercase, and "small" if it is not, and this result is inserted in the output as determined by the position of the format string {0}.

Try another CLR example that uses the Console::ReadKey() function in a loop and explores the ConsoleKeyInfo class a little more.

# TRY IT OUT Reading Key Presses

Create a CLR console program and add the following code to main():

![](bbox=[0.08, 0.48, 0.15, 0.55])

```
// Ex3_16.cpp : main project file.
// Testing key presses in a loop.
#include "stdafx.h"
using namespace System;

int main(array<System::String ^> ^args)
{
    Console::WriteLine(L"Press a key combination - press Escape to quit.");
    ConsoleKeyInfo keyPress;

do
    {
    keyPress = Console::ReadKey(true);
    Console::WriteLine(L"You pressed");
    if(safe_cast<int>(keyPress.Modifiers) > 0)
        Console::Write(L"{0} ", keyPress.Modifiers);
    Console::WriteLine(L"{0} which is the {1} character",
        keyPress.Key, keyPress.KeyChar);
    }while(keyPress.Key != ConsoleKey::Escape);
    return 0;
}
```

code snippet Ex3_16.cpp

The following is some sample output from this program:

```
Press a key combination - press Escape to quit.
You pressed Shift, B which is the B character
You pressed Shift, Control, N which is the ? character
```