case for String that we saw earlier. A type without comparison operators is another option. Such types are unordered and not equality comparable.

After we figure out how the class should behave, we can decide which comparison operations a class needs. In general, every type should either overload

+   - **equality** only operator== and operator!=;
+   - **ordering** all comparison operators;
+   - **neither** none of the comparison operators.

With that, we have the comparison category and the required operators, whether they can be defaulted is a separate question.

# 6.4.2 The comparison strength: strong or weak

The next question is the category strength, whether it is strong or weak. This is only relevant if before we decided that the class provides ordering. Here the question for our type is, if we compare two objects, are they equal or equivalent? For example, String earlier is equal and so, the strength is strong. Should String compare the stored name only in a case-insensitive manner, the strength would be weak and the result of two strings being the same would not be equal but equivalent. Another class, for example, could access the stored name and perform a case-sensitive comparison, which would lead to another result.

For comparison-strength decision, you can use the following rule of thumb. Use strong if everything that is copied, in the copied constructor, is also part of the comparison. If only a subset of what is copied is compared, use weak. Subset also means that, if the comparison is done in a special way, as in case-insensitive comparison of a string. The strength then is also weak. The type strong_ordering corresponds to the term total ordering in mathematics.

As a real-world example for a strong_ordering consider the Russian Matrjoschka dolls. They are made of wood and usually colorfully painted. They come in an egg-like shape and are nestable. You either start or end up with a single piece that contains all the others. They nest into each other perfectly. There is only one order of sorting them by size. It cannot be changed without damaging the dolls, and there are never two of the same size in a set. This represents a strong ordering.