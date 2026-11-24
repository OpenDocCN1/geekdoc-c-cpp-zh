```
```cpp
lookup["TEN"] = TEN;
lookup["JACK"] = JACK;
lookup["QUEEN"] = QUEEN;
lookup["KING"] = KING;
// Convert the string to uppercase
transform(initString.begin(), initString.end(),
          initString.begin(), toupper);
// Get the corresponding enum
myValue = lookup[initString];
}
//******************************************************************
Values::Values(int initInt)
{ myValue = Value(initInt); }
//******************************************************************
string Values::toString() const
{
    string valueString[13] = {"ACE", "TWO", "THREE", "FOUR",
                              "FIVE", "SIX", "SEVEN", "EIGHT", "NINE", "TEN", "JACK",
                              "QUEEN", "KING"};
    return valueString[myValue];
}
//******************************************************************
int Values::toInt() const
{ return int(myValue); }
//******************************************************************
bool Values::operator<(Values otherValue) const
{
    return myValue < otherValue.toInt();
}
//******************************************************************
bool Values::operator==(Values otherValue) const
{
    return myValue == otherValue.toInt();
}
```
```

TESTING: A proper driver for these classes should exercise them as much as possible. Here we are limited by space to some basic tests. We can create a deck and deal out some cards to see that they are initially in order. Then the deck can be shuffled before we test isThere with a random query that is input by the user. Using **empty**, we can control a second loop that deals out the rest of the cards. At each stage, we can test **size** by outputting the size of the deck. That covers all of the operations in **Deck**, which in turn runs through all of the values in **Card**, although it does not cover the relational operators (except as they are used by **find**). Again, with the exception of the relational operators, this strategy covers all of the operations in **Values** and **Suits**. Here is the driver that implements these tests: