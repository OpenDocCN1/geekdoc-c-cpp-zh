Just as RTRIM() and LTRIM() remove padding characters, RPAD() and LPAD() add characters to a string. For example, you might want to add specific identification characters to a string that is part of an order number, in a database used for sales. When you use the padding functions, the required elements are the string, the target length, and the padding character. For example, pad the string needle with the X character until the string is 10 characters long using this query:

```
SELECT RPAD('needle', 10, 'X');
```

You will see this result:

```
+----------------------------+
| RPAD('needle', 10, 'X')    |
+----------------------------+
| needleXXXX                 |
+----------------------------+
1 row in set (0.00 sec)
```

# Location and Position Functions

The group of location and position functions is useful for finding parts of strings within other strings. The LOCATE() function returns the position of the first occurrence of a given substring within the target string. For example, you can look for a needle in a haystack:

```
SELECT LOCATE('needle', 'haystackneedlehaystack');
```

You should see this result:

```
+-------------------------------------------+
| LOCATE('needle', 'haystackneedlehaystack') |
+-------------------------------------------+
|                                         9 |
+-------------------------------------------+
1 row in set (0.00 sec)
```

The substring needle begins at position 9 in the target string. If the substring cannot be found in the target string, MySQL returns 0 as a result.

# NOTE

Unlike position counting within most programming languages, which start at 0, position counting using MySQL starts at 1.

An extension of the LOCATE() function is to use a third argument for starting position. If you start looking for needle in haystack before position 9, you'll receive a result. Otherwise, because needle starts at position 9, you'll receive a 0 result if you specify a greater starting position.