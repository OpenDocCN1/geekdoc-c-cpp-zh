```
cout << "Memory allocation failed,"
             << " program terminated.";
        exit(1);
        }
        strcpy_s(pstr, index-bufindex, buffer); // Copy substring to new memory
        return pstr; // Return substring in new memory
        }
        else
        numl--; // Reduce count of '(' to be matched
        break;
        case '(':
        numl++; // Increase count of '(' to be
        break; // matched
        }
        ) while(*(str + index++) != '\0'); // Loop - don't overrun end of string
        cout << "Ran off the end of the expression, must be bad input."
             << endl;
        exit(1);
        }
```

code snippet Ex6_10Extended.cpp

# How the Function Functions

You declare a `char` array to temporarily hold the substring. You don't know how long the substring will be, but it can't be more than `MAX` characters. You can't return the address of `buffer` to the calling function, because it is local and will be destroyed on exit from the function; therefore, you need to allocate some memory on the free store when you know how long the string is. You do this by declaring a variable `pstr` of type "pointer to `char`," which you return by value when you have the substring safe and sound in the free store memory.

You declare a counter `numl` to keep track of left parentheses in the substring (as I discussed earlier). The initial value of `index` (when the function begins execution) is stored in the variable `bufindex`. You use this in combination with incremented values of `index` to index the array `buffer`.

The executable part of the function is basically one big `do-while` loop. The substring is copied from `str` to `buffer` one character on each loop iteration, with a check for left or right parentheses during each cycle. If a left parenthesis is found, `numl` is incremented, and if a right parenthesis is found and `numl` is non-zero, it is decremented. When you find a right parenthesis and `numl` is zero, you have found the end of the substring. The `')'` in the substring in `buffer` is then replaced by `'\0'`, and sufficient memory is obtained on the free store to hold the substring. The substring in `buffer` is then copied to the memory you obtained through the operator `new` by using the `strcpy_s()` function that is declared in the `cstring` header file; this is a safe version of the old `strcpy()` function that is declared in the same header. This function copies the string specified by the third argument, `buffer`, to the address specified by the first argument, `pstr`. The second argument is the length of the destination string, `pstr`.