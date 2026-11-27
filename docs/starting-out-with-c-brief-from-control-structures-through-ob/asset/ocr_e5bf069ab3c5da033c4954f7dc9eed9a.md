```
// Use the prefix ++ operator.
cout << "Demonstrating prefix ++ operator.\n";
for (count = 0; count < 12; count++)
{
    first = ++second;
    cout << "first: " << first.getFeet() << " feet, ";
    cout << first.getInches() << " inches. ";
    cout << "second: " << second.getFeet() << " feet, ";
    cout << second.getInches() << " inches.\n";
}
// Use the postfix ++ operator.
cout << "\nDemonstrating postfix ++ operator.\n";
for (count = 0; count < 12; count++)
{
    first = second++;
    cout << "first: " << first.getFeet() << " feet, ";
    cout << first.getInches() << " inches. ";
    cout << "second: " << second.getFeet() << " feet, ";
    cout << second.getInches() << " inches.\n";
}
return 0;
}
```

# Program Output

Demonstrating prefix ++ operator.
first: 1 feet 6 inches. second: 1 feet 6 inches.
first: 1 feet 7 inches. second: 1 feet 7 inches.
first: 1 feet 8 inches. second: 1 feet 8 inches.
first: 1 feet 9 inches. second: 1 feet 9 inches.
first: 1 feet 10 inches. second: 1 feet 10 inches.
first: 1 feet 11 inches. second: 1 feet 11 inches.
first: 2 feet 0 inches. second: 2 feet 0 inches.
first: 2 feet 1 inches. second: 2 feet 1 inches.
first: 2 feet 2 inches. second: 2 feet 2 inches.
first: 2 feet 3 inches. second: 2 feet 3 inches.
first: 2 feet 4 inches. second: 2 feet 4 inches.
first: 2 feet 5 inches. second: 2 feet 5 inches.

Demonstrating postfix ++ operator.
first: 2 feet 5 inches. second: 2 feet 6 inches.
first: 2 feet 6 inches. second: 2 feet 7 inches.
first: 2 feet 7 inches. second: 2 feet 8 inches.
first: 2 feet 8 inches. second: 2 feet 9 inches.
first: 2 feet 9 inches. second: 2 feet 10 inches.
first: 2 feet 10 inches. second: 2 feet 11 inches.
first: 2 feet 11 inches. second: 3 feet 0 inches.
first: 3 feet 0 inches. second: 3 feet 1 inches.
first: 3 feet 1 inches. second: 3 feet 2 inches.
first: 3 feet 2 inches. second: 3 feet 3 inches.
first: 3 feet 3 inches. second: 3 feet 4 inches.
first: 3 feet 4 inches. second: 3 feet 5 inches.