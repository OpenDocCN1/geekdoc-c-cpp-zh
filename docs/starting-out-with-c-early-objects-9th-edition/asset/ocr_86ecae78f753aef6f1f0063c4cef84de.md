These statements declare two strongly typed enums, Presidents and VicePresidents. Notice that they look like regular enum declarations, except that the word class appears after enum. Although both enums contain the same enumerator, ROOSEVELT, these declarations will compile without an error.

When you use a strongly typed enumerated data type, however, you must prefix every enumerator you reference with the name of the enum it belongs to, followed by the :: operator. Here are three examples:

```
Presidents prez = Presidents::ROOSEVELT;
VicePresidents vp1 = VicePresidents::ROOSEVELT;
VicePresidents vp2 = VicePresidents::SHERMAN;
```

The first statement defines a Presidents variable named prez and initializes it with the Presidents::ROOSEVELT enumerator. The second statement defines a VicePresidents variable named vp1 and initializes it with the VicePresidents::ROOSEVELT enumerator. The third statement defines a VicePresidents variable named vp2 and initializes it with the VicePresidents::SHERMAN enumerator. Notice that even though the enumerator SHERMAN is only a member of one of the enumerated data types, it still must be preceded by the name of the enum it belongs to.

Here is an example of an if statement that compares the prez variable with an enumerator:

```
if (prez == Presidents::ROOSEVELT)
    cout << "Roosevelt is president!\n";
```

Strongly typed enumerators are stored as integers, like regular enumerators. However, if you want to retrieve a strongly typed enumerator's underlying integer value, you must use a cast operator. Here is an example that assigns the underlying integer value of the Presidents::ROOSEVELT enumerator to the variable x.

```
int x = static_cast<int>(Presidents::ROOSEVELT);
```

Here is another example. It displays the integer values of the Presidents::TAFT and the Presidents::MCKINLEY enumerators

```
cout << static_cast<int>(Presidents::ROOSEVELT) << " "
     << static_cast<int>(Presidents::TAFT) << endl;
```

When you declare a strongly typed enum, you can optionally specify any integer data type as the underlying type. You simply write a colon (:) after the enum name, followed by the desired data type. For example, the following statement declares an enum that uses the char data type for its enumerators:

```
enum class Day : char { MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY };
```

The following statement shows another example. This statement declares an enum named Water that uses unsigned as the data type of its enumerators. Additionally, values are assigned to the enumerators.

```
enum class Water : unsigned { FREEZING = 32, BOILING = 212 };
```

Program 7-16 illustrates the use of strongly typed enumerated data types.