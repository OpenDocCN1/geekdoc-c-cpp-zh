You don't have to accept the default type for the enumerators. You can explicitly specify the enumerator type as any integer type except wchar_t. Here's an example that shows how you do that:

```
```
enum Workdays : unsigned long {Mon, Tues, Wed, Thurs, Fri} tomorrow;
```
```

The enumerators for Workdays will be of type unsigned long.

The enumerator names are exported into the enclosing scope by default. This is why there is no need to qualify their names. This can create a problem. Look at these two enumerations:

```
```
enum Suit {Clubs, Diamonds, Hearts, Spades};
enum Jewels {Diamonds, Emeralds, Opals, Rubies, Sapphires};
```
```

If you put these definitions in main() they won't compile. Both sets of enumerator names are in the enclosing scope, that is, throughout the body of main(). The Jewels enumeration is seen to redefine Diamonds, which is not allowed.

# Type-safe Enumerations

C++ 11 introduced a new form of enumeration. These enumerations are said to be type-safe because implicit conversion of enumerator values to another type will not occur. You use the class keyword following enum to specify the new enumeration type. Here's an example:

```
```
enum class Suit {Clubs, Diamonds, Hearts, Spades};
```
```

The enumerator names are not exported into the enclosing scope. You must always qualify them using the type name, like this:

```
```
Suit suit {Suit::Diamonds};
```
```

You can rewrite the two enumerations from the previous section that did not compile as type-safe enumerations:

```
```
enum class Suit {Clubs, Diamonds, Hearts, Spades};
enum class Jewels {Diamonds, Emeralds, Opals, Rubies, Sapphires};
```
```

These statements will compile. There are no name conflicts because the enumerator names are not exported into the enclosing scope. You must always qualify the enumerator names with the type name so Suit::Diamonds is always distinct from Jewels::Diamonds.

If you want to convert an enumerator value to another type, you can use an explicit cast. For example:

```
```
Suit suit{Suit::Diamonds}; // Create and initialize suit
int suitValue{static_cast<int>(suit)}; // Convert suit to int
```
```

This will not compile without the explicit conversion of suit to type int.

The enumerator values are type int by default, but you can change this:

```
```
enum class Jewels : char {Diamonds, Emeralds, Opals, Rubies, Sapphires};
```
```

Here, enumerator values will be of type char. The next example demonstrates aspects of both kinds of enumerations.