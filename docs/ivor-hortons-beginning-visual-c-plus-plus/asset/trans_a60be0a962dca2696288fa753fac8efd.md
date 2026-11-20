

![](img/285328c3dc38864544b261ce1963585c_375_0.png)

### FIGURE 6-8 括号之间的子字符串

Because the string you extract here contains subexpressions enclosed within parentheses, eventually extract() is called again to deal with those.

The function extract() also needs to allocate memory for the substring and return a pointer to it. Of course, the index to the current position in the original string must end up selecting the character following the substring, so the parameter for that should be specified as a reference. The prototype of extract(), therefore, is as follows:

```
char * extract(char * str, int * index); //Function to extract a substring
```

You can now have a shot at the definition of the function.

![](img/285328c3dc38864544b261ce1963585c_375_1.png)

```
// Function to extract a substring between parentheses
// (requires <cstring> header file)
char * extract(char * str, int * index)
{
    char buffer[MAX];
    char * pstr(nullptr);        // Pointer to new string for return
    int numl(0);                 // Count of left parentheses found
    int bufindex(index);         // Save starting value for index

    do
    {
        buffer[index - bufindex] = *(str + index);
        switch(buffer[index - bufindex])
        {
            case ')':
                if(0 == numl)
                {
                    buffer[index - bufindex] = '\0';   // Replace ')' with '\0'
                    ++index;
                    pstr = new char[index - bufindex];
                    if(pstr)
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
    // matched
    break;
    } while(*(str + index++) != '\0'); // Loop - don't overrun end of string
    cout << "Ran off the end of the expression, must be bad input."
         << endl;
    exit(1);
}
```

code snippet Ex6_10Extended.cpp

## How the Function Functions

You declare a char array to temporarily hold the substring. You don't know how long the substring will be, but it can't be more than MAX characters. You can't return the address of buffer to the calling function, because it is local and will be destroyed on exit from the function; therefore, you need to allocate some memory on the free store when you know how long the string is. You do this by declaring a variable pstr of type “pointer to char,” which you return by value when you have the substring safe and sound in the free store memory.

You declare a counter numl to keep track of left parentheses in the substring (as I discussed earlier). The initial value of index (when the function begins execution) is stored in the variable bufindex. You use this in combination with incremented values of index to index the array buffer.

The executable part of the function is basically one big do-while loop. The substring is copied from str to buffer one character on each loop iteration, with a check for left or right parentheses during each cycle. If a left parenthesis is found, numl is incremented, and if a right parenthesis is found and numl is non-zero, it is decremented. When you find a right parenthesis and numl is zero, you have found the end of the substring. The ‘)’ in the substring in buffer is then replaced by ‘\0’, and sufficient memory is obtained on the free store to hold the substring. The substring in buffer is then copied to the memory you obtained through the operator new by using the strcpy_s() function that is declared in the cstring header file; this is a safe version of the old strcpy() function that is declared in the same header. This function copies the string specified by the third argument, buffer, to the address specified by the first argument, pstr. The second argument is the length of the destination string, pstr.

If you fall through the bottom of the loop, it means that you hit the '\0' at the end of the expression in str without finding the complementary right bracket, so you display a message and terminate the program.

## Running the Modified Program

After replacing the number() function in the old version of the program, adding the #include statement for <cstring>, and incorporating the prototype and the definition for the new extract() function you have just written, you're ready to roll with an all-singing, all-dancing calculator. If you have assembled all that without error, you can get output something like this:

```
Welcome to your friendly calculator.
Enter an expression, or an empty line to quit.
1/(14/(1*(1+1)))
= 0.6
(1/2-1/3)*(1+1/3-1/4)*(1/4-1/5)
= 0.000694444
3.5*(1.25-3/-1.333-2.1+1.6)-1
= 8.55507
2,4-3-4
Arrghh!*#!! There's an error
```

The friendly and informative error message in the last output line is due to the use of the comma instead of the decimal point in the expression above it, in what should be 2.4. As you can see, you get nested parentheses to any depth with a relatively simple extension of the program, all due to the amazing power of recursion.

## C++/CLI PROGRAMMING

Just about everything discussed so far in relation to functions for native C++ applies equally well to C++/CLI language code with the proviso that parameter types and return types will be fundamental types, which, as you know, are equivalent to value class types in a CLR program, tracking handle types, or tracking reference types. Because you cannot perform arithmetic on the address stored in a tracking handle, the coding techniques that I demonstrated for treating parameters that are native C++ arrays as pointers on which you can perform arithmetic operations do not apply to C++/CLI arrays. Many of the complications that can arise with arguments to native C++ functions disappear, but there is still the odd trap in C++/CLI for the unwary. A CLR version of the calculator can help you understand how functions look written in C++/CLI.

The throw and catch mechanism for exceptions works much the same in CLR programs as it does in native C++ programs, but there are some differences. The exceptions that you throw in a C++/CLI program must always be thrown using tracking handles. Consequently, you should always be throwing exception objects and, as far as possible, you should avoid throwing literals, especially string literals. For example, consider this try-catch code:

```
try
{
    throw L"Catch me if you can.";
}
catch(String^ ex)
{
    Console::WriteLine(L"String^: (0)",ex);
}
```

The catch block cannot catch the object thrown here, because the throw statement throws an exception of type const wchar_t*, not of type String^. To catch the exception as thrown, the catch block needs to be:

```
try
{
    throw L"Catch me if you can.";
}
catch(const wchar_t* ex) // OK. The exception thrown is of this type
{
    String^ ex = gcnew String(ex);
    Console::WriteLine(L"wchar_t: (0)", ex);
}
```

This catch block catches the exception because it now has the correct type.

To throw the exception so that it can be caught by the original catch block, you must change the code in the try block:

```
try
{
    throw gcnew String(L"Catch me if you can.");
}
catch(String^ ex) // OK. Exception thrown is of this type
{
    Console::WriteLine(L"String^: (0)", ex);
}
```

Now, the exception is a String object and is thrown as type String^, a handle that references the string.

You can use function templates in your C++/CLI programs, but you have an additional capability called generic functions that looks remarkably similar; however, there are significant differences.

## Understanding Generic Functions

Although generic functions appear to do the same thing as function templates and, therefore, at first sight, seem superfluous, generic functions work rather differently from template functions, and the differences make them a valuable additional capability in CLR programs. When you use a function template, the compiler generates the source code for each function that you request from the template; this generated code is then compiled along with the rest of your program code. In some cases, this can result in many functions being generated, and the size of the execution module may be increased substantially. On the other hand, a generic function specification is itself compiled, and when you call a function that matches the generic function specification, actual types are substituted for the type parameters at execution time. No extra code is generated at compile time, and the code-bloat that can arise with template functions does not occur.

