```
12:     if (userInput == 'y')
13:     {
14:         isSunny = new bool;
15:         *isSunny = true;
16:     }
17:
18:     // isSunny contains invalid value if user entered 'n'
19:     cout << "Boolean flag sunny says: " << *isSunny << endl;
20:
21:     // delete being invoked also when new wasn't
22:     delete isSunny;
23:
24:     return 0;
25: }
```

# Output

First run:
Is it sunny (y/n)? y
Boolean flag sunny says: 1

Second run:
Is it sunny (y/n)? n
<CRASH!>

# Analysis

This sample contains problems that have been intentionally programmed to explain poor pointer hygiene. Do not be surprised if your compiler complains. Note how memory is allocated and assigned to the pointer in Line 14, which is conditionally executed when the user presses `y` for yes. For all other inputs of the user, this `if` block is not executed, and the pointer `isSunny` remains invalid. Thus, when the user presses `n` in the second run, the application crashes because `isSunny` contains an invalid memory address, and dereferencing an invalid pointer in Line 19 causes problems.

Similarly, invoking `delete` on this pointer, as shown in Line 22, which has not been allocated for using `new`, is equally wrong. If you have a copy of a pointer, you need to be calling `delete` on only one of them; you also need to avoid having copies of a pointer floating around.

A better (that is, safer and more stable) version of this program would be one where pointers are initialized, used where their values are valid, and released only once and only when valid.

# Dangling Pointers (Also Called Stray or Wild Pointers)

Note that any valid pointer is invalid after it has been released using `delete`. In other words, even the valid pointer `isSunny` in Listing 8.13 would be invalid after the call to `delete` in