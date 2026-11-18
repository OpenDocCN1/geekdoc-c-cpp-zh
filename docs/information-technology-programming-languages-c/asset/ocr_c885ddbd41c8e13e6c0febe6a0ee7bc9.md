+   - \D and [[:digit:]]
+   - \s and [[:space:]]
+   - \S and [[:space:]]
+   - \w and [[:alnum:]]
+   - \W and [[:alnum:]]

8 A ClassName production when used in a ClassAtomCollatingElement production is not valid if the value returned by traits_inst.lookup_collatename for that name is an empty string.

9 The results from multiple calls to traits_inst.lookup_classname can be bitwise OR'ed together and subsequently passed to traits_inst.ictype.

10 A ClassName production when used in a ClassAtomEquivalence production is not valid if the value returned by traits_inst.lookup_collatename for that name is an empty string or if the value returned by traits_inst.transform_primary for the result of the call to traits_inst.lookup_collatename is an empty string.

11 When the sequence of characters being transformed to a finite state machine contains an invalid class name the translator shall throw an exception object of type regex_error.

12 If the CV of a UnicodeEscapeSequence is greater than the largest value that can be held in an object of type char the translator shall throw an exception object of type regex_error. [Note: This means that values of the form "uxxxx" that do not fit in a character are invalid. — end note]

13 Where the regular expression grammar requires the conversion of a sequence of characters to an integral value, this is accomplished by calling traits_inst.value.

14 The behavior of the internal finite state machine representation when used to match a sequence of characters is as described in ECMA-262. The behavior is modified according to any match_flag_type flags (31.5.2) specified when using the regular expression object in one of the regular expression algorithms (31.11). The behavior is also localized by interaction with the traits class template parameter as follows:

+   (14.1) — During matching of a regular expression finite state machine against a sequence of characters, two characters c and d are compared using the following rules:

+   (14.1.1) — if (flags() & regex_constants::icase) the two characters are equal if traits_inst.translate_nocase(c) == traits_inst.translate_nocase(d);

+   (14.1.2) — otherwise, if (flags() & regex_constants::collate) the two characters are equal if traits_inst.translate(c) == traits_inst.translate(d);

+   (14.1.3) — otherwise, the two characters are equal if c == d.

+   (14.2) — During matching of a regular expression finite state machine against a sequence of characters, comparison of a collating element range c1-c2 against a character c is conducted as follows: if flags() & regex_constants::collate is false then the character c is matched if c1 <= c && c <= c2, otherwise c is matched in accordance with the following algorithm:

```
string_type str1 = string_type(1,
                               flags() & icase ?
                               traits_inst.translate_nocase(c1) : traits_inst.translate(c1);
string_type str2 = string_type(1,
                               flags() & icase ?
                               traits_inst.translate_nocase(c2) : traits_inst.translate(c2);
string_type str = string_type(1,
                               flags() & icase ?
```