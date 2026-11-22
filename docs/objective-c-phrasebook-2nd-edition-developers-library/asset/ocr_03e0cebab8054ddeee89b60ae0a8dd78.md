expect this to compare the string to the result of sending -stringValue to the number, but it doesn't.

This is important, because equality has to be commutative. If [a isEqual: b], then a lot of code will assume that [b isEqual: a]. This is especially true in collection classes. If you insert two objects into an NSMutableSet, for example, where the equality holds in one direction but not the other, then the result is undefined.

Often, when you want to compare strings—or, indeed, any objects—you want to find out not just whether they are equal, but their ordering. This is where things start to get a little complicated for strings. Given two numbers, there is a single canonical ordering between them. For strings, there are several well-defined strong orderings. Which order should "étoile", "Étoile", and "Étoile" be arranged in?

If you are doing a case-insensitive comparison, the first and last ones will have equal rank. Whether accented letters come immediately before or after their unaccented variants, or before or after all unaccented letters, depends on your locale. When you have a list of files, the user might get irritated if you sort "file10" before "file2," even though that's the dictionary order of the two filenames.

For simple comparisons, based solely on the character values, you can use the —compare: method. This, like all other comparison