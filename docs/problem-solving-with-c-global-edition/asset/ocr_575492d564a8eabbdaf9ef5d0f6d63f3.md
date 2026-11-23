```
void output();
//Postcondition: A dollar sign and the amount of money
//recorded in the calling object has been output to
//the screen.
```

private: long all_cents;
};

You also must add the following definition of the function name output. (The old definition of output stays, so that there are two definitions of output.)

```
void Money::output()
{
    output(cout);
}
```

The following longer version of the function definition also works:

```
//Uses cstdlib and iostream
void Money::output()
{
    long positive_cents, dollars, cents;
    positive_cents = labs(all_cents);
    dollars = positive_cents/100;
    cents = positive_cents%100;
    if (all_cents < 0)
        cout << "-$" << dollars << '.';
    else
        cout << "$" << dollars << '.';
    if (cents < 10)
        cout << '0';
    cout << cents;
}
```

You can also overload the member function input so that a call like purse.input(); means the same as purse.input(cin);

And, of course, you can combine this enhancement with the enhancements from previous Self-Test Exercises to produce one highly improved class Money.

+   6. If the user enters $-9.95 (instead of -$9.95), the function input will read the '$' as the value of one_char, the -9 as the value of dollars, the '.' as the value of decimal_point, and the '9' and '5' as the values of digit1 and digit2. That means it will set dollars equal to -9 and cents equal