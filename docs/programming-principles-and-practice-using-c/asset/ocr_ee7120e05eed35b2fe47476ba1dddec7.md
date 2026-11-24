The C++ language reserves many (about 70) names as “keywords.” We list them in §A.3.1. You can’t use those to name your variables, types, functions, etc. For example:

```
int if = 7; // error: “if” is a keyword
```

You can use names of facilities in the standard library, such as string, but you shouldn’t. Reuse of such a common name will cause trouble if you should ever want to use the standard library:

```
int string = 7; // this will lead to trouble
```

When you choose names for your variables, functions, types, etc., choose meaningful names; that is, choose names that will help people understand your program. Even you will have problems understanding what your program is supposed to do if you have littered it with variables with “easy to type” names like x1, x2, s3, and p7. Abbreviations and acronyms can confuse people, so use them sparingly. These abbreviations were obvious to us when we wrote them, but we expect you’ll have trouble with at least one:

+   - mtbf
+   - TLA
+   - myw
+   - NBV

We expect that in a few months, we’ll also have trouble with at least one.

Short names, such as x and i, are meaningful when used conventionally; that is, x should be a local variable or a parameter (see §4.5 and §8.4) and i should be a loop index (see §4.4.2.3).

Don’t use overly long names; they are hard to type, make lines so long that they don’t fit on a screen, and are hard to read quickly. These are probably OK:

+   - partial_sum
+   - element_count
+   - stable_partition

These are probably too long:

+   - the_number_of_elements
+   - remaining_free_slots_in_symbol_table

Our “house style” is to use underscores to separate words in an identifier, such as element_count, rather than alternatives, such as elementCount and ElementCount. We never use names with all capital letters, such as ALL_CAPITAL_LETTERS,