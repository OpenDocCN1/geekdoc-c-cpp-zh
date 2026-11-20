```
cout << "Enter Y/y to play the game: "; //Step 6f
cin >> response; //Step 6g
cout << endl;
}//end while
displayResults(gameCount, winCount1,
winCount2); //Step 7
return 0;
}//end main
//Place the definitions of the functions displayRules,
//validSelection, retrievePlay, convertEnum, winningObject,
//gameResult, and displayResults as described previously here.
```

# Namespaces

In July 1998, ANSI/ISO Standard C++ was officially approved. Most recent compilers are also compatible with ANSI/ISO Standard C++. (To be absolutely sure, check your compiler's documentation.) The two standards, Standard C++ and ANSI/ISO Standard C++, are virtually the same. The ANSI/ISO Standard C++ language has some features that are not available in Standard C++, which the remainder of this chapter addresses. In subsequent chapters, unless specified otherwise, the C++ syntax applies to both standards. First, we discuss the namespace mechanism of the ANSI/ISO Standard C++, which was introduced in Chapter 2.

When a header file, such as iostream, is included in a program, the global identifiers in the header file also become the global identifiers in the program. Therefore, if a global identifier in a program has the same name as one of the global identifiers in the header file, the compiler generates a syntax error (such as "identifier redefined"). The same problem can occur if a program uses third-party libraries. To overcome this problem, third-party vendors begin their global identifiers with a special symbol. In Chapter 2, you learned that because compiler vendors begin their global identifier names with an underscore (_), to avoid linking errors, you should not begin identifier names in your program with an underscore (_).

ANSI/ISO Standard C++ tries to solve this problem of overlapping global identifier names with the namespace mechanism.

The general syntax of the statement namespace is:

```
{ namespace namespace_name
members
}
```

where members is usually named constants, variable declarations, functions, or another namespace. Note that namespace_name is a C++ identifier.