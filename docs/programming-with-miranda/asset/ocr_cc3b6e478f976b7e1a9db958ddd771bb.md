# Special characters and strings

The convention for special characters also extends to strings, with "\"" representing a string containing the double quotes single character. Similarly, the string "\'Buy us a drink\'" will appear as the characters "Buy us a drink". Notice that the two-character sequence is considered to be a single character, hence:

```
Miranda # "\'Buy us a drink\'"
16
```

# Number to string type conversion

It is possible to represent a number as a string of characters using the general purpose show keyword or by the more specific shownum function. For example:

```
Miranda "mir" ++ (show 123) ++ "anda"
mir123anda
```

```
Miranda "mir" ++ (shownum 123) ++ "anda"
mir123anda
```

```
Miranda (shownum (12 * 3)) ++ "anda"
36anda
```

# 1.3.4 Booleans

Boolean values are truth values, denoted by the type name bool. Data values of type bool are represented by one of the two constant values True and False.

Data values of type bool may be operated on by special logical operators shown in Table 1.3 or be produced as a result of the relational operators (>,>=,<,<=,=,~=).

# Table 1.3 Logical operations on Booleans.

| ~ | logical negation |
|---|---|
| & | logical conjunction |
| \/ | logical disjunction |

The following presents some simple examples of their use. Especial notice should be taken of the fact that the sign = is used both as a way of giving an identifier to a value, within a script file, and to check if two values are equal. This is shown in the following sample session (where x already has the value 3):