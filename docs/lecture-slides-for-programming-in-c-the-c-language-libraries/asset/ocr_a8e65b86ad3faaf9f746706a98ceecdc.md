# Scoped Enumerations

+   - scoped enumeration similar to unscoped enumeration, except
+     - all enumerators are placed in scope of enumeration itself
+     - integral type to used to hold enumerator values can be explicitly specified
+     - conversions involving scoped enumerations are stricter (i.e., more type safe)
+   - class or struct added after enum keyword to make enumeration scoped
+   - scope resolution operator (i.e., “::”) used to access enumerators
+   - scoped enumerations should probably be preferred to unscoped ones
+   - example:

```
enum struct Season {
    spring, summer, fall, winter
};

enum struct Suit : unsigned char {
    clubs, diamonds, hearts, spades
};

Season season = Season::summer;
Suit suit = Suit::spades;
```