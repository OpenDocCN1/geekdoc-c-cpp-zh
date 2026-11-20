+   - enumerated type provides way to describe range of values that are represented by named constants called enumerators
+   - object of enumerated type can take any one of enumerators as value
+   - enumerator values represented by some integral type
+   - enumerator can be assigned specific value (which may be negative)
+   - if enumerator not assigned specific value, value defaults to zero if first enumerator in enumeration and one greater than value for previous enumerator otherwise

+   - example:
+     ```
+     enum Suit {
+       Clubs, Diamonds, Hearts, Spades
+     };
+     
+     Suit suit = Clubs;
+     ```

+   - example:
+     ```
+     enum Suit {
+       Clubs = 1, Diamonds = 2, Hearts = 4, Spades = 8
+     };
+     ```