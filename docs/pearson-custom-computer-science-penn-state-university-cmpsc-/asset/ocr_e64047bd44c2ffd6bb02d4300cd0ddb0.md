# Program 11 (continued)

```
{
    int floors, rooms, suites;

    floors = 15;
    rooms = 300;
    suites = 30;
    cout << "The Grande Hotel has " << floors << " floors\n";
    cout << "with " << rooms << " rooms and " << suites;
    cout << " suites.\n";
    return 0;
}
```

# Program Output

The Grande Hotel has 15 floors
with 300 rooms and 30 suites.

# Integer and Long Integer Literals

In C++, if a numeric literal is an integer (not written with a decimal point) and it fits within
the range of an int (see Table 6 for the minimum and maximum values), then the numeric
literal is treated as an int. A numeric literal that is treated as an int is called an integer
literal. For example, look at lines 9, 10, and 11 in Program 11:

```
floors = 15;
rooms = 300;
suites = 30;
```

Each of these statements assigns an integer literal to a variable.

One of the pleasing characteristics of the C++ language is that it allows you to control
almost every aspect of your program. If you need to change the way something is stored in
memory, the tools are provided to do that. For example, what if you are in a situation where
you have an integer literal, but you need it to be stored in memory as a long integer? (Rest
assured, this is a situation that does arise.) C++ allows you to force an integer literal to be
stored as a long integer by placing the letter L at the end of the number. Here is an example:

```
long amount;
amount = 32L;
```

The first statement defines a long variable named amount. The second statement assigns
the literal value 32 to the amount variable. In the second statement, the literal is written as
32L, which makes it a long integer literal. This means the literal is treated as a long.

If you want an integer literal to be treated as a long long int, you can append LL at the
end of the number. Here is an example:

```
long long amount;
amount = 32LL;
```

The first statement defines a long long variable named amount. The second statement
assigns the literal value 32 to the amount variable. In the second statement, the literal is
written as 32LL, which makes it a long long integer literal. This means the literal is treated
as a long long int.