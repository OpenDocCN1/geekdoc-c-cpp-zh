```
switch(dice)
{
    case 1: cout << ptr << ptr1;
    break;
    case 2: cout << ptr << ptr2;
    break;
    case 3: cout << ptr << ptr3;
    break;
    case 4: cout << ptr << ptr4;
    break;
    case 5: cout << ptr << ptr5;
    break;
    case 6: cout << ptr << ptr6;
    break;
    default: cout << "Sorry, you haven't got a lucky star.";
}
cout << endl;
return 0;
}
```

# How It Works

The array in Ex4_05.cpp has been replaced by the six pointers, ptr1 to ptr6, each initialized with the name of a star. You have also defined ptrx, initialized with the phrase that you'll use at the start of a normal output line. Because you have discrete pointers, it is easier to use a switch statement to select the appropriate output message rather than an if, as you did in the original version. Incorrect values entered are taken care of by the default option of the switch.

Outputting the string pointed to couldn't be easier. As you can see, you simply write the pointer name. It may cross your mind at this point that in Ex4_06.cpp you wrote a pointer name in the output statement, and the address that it contained was displayed. Why is it different here? The answer is in the way the stream output operation views a pointer of type 'pointer to char'. It treats a pointer of this type in a special way, in that it regards it as a string (which is an array of char), and so outputs the string, rather than its address.

Using pointers has eliminated the waste of memory that occurred with the array version of this program, but the program seems a little long-winded now. There must be a better way. Indeed there is — using an array of pointers.

# TRY IT OUT Arrays of Pointers

With an array of pointers of type char, each element can point to an independent string, and the lengths of each of the strings can be different. You can define an array of pointers in the same way that you define a normal array. Let's go straight to rewriting the previous example using a pointer array:

```
// Ex4_08.cpp
// Initializing pointers with strings
#include <iostream>
```