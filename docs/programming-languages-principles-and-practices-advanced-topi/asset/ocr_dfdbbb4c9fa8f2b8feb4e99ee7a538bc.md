+   6.35
+   (a) List the predefined identifiers in Python and describe their meanings.
+   (b) Does C have predefined identifiers? Explain.
+   (c) Does Ada have predefined identifiers? Explain.

+   6.36
+   (a) One measure of the complexity of a language is the number of reserved words in its syntax. Compare the number of reserved words in C, C++, Ada, and Java.
+   (b) One could argue that the preceding comparison is misleading because of the use of predefined identifiers in Pascal and standard (predefined) libraries in C++, Java, and Ada. Discuss the pros and cons of adding the number of predefined identifiers or the number of library identifiers into the comparison.

6.37 Here is a legal Pascal program:

```
program yech;
var true, false: boolean;
begin
  true := 1 = 0;
  false := true;
  ...
  ...
end.
```

What values do true and false have in this program? What design principle does this violate? Is this program possible in Ada? In C? In C++? In Java?

6.38 Is it possible to have a language without any reserved words? Discuss.

6.39 Some languages use format to distinguish the beginning and ending of structures, as follows:

```
if (x == 0)
  (* all indented statements here are part of the if *)
else
  (* all indented statements here are part of the else *)
  (* statements that are not indented are outside the else *)
```

Discuss the advantages and disadvantages of this for (a) writing programs in the language, and (b) writing a translator. (This rule, sometimes called the Offside rule, is used in Haskell; see Landin [1966].)

6.40 A number is defined in the grammar of Figure 6.17 using a left-recursive rule. However, it could also be defined using a right-recursive rule:
number → digit number | digit
Which is better, or does it matter? Why?

6.41 In Exercise 6.21, a decimal constant was defined using the rule:
decimal-number → number [ . number ]