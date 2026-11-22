One way to specify a class of characters is by listing them within square brackets. So we could achieve what we want, cumbersomely, by writing:

```
(9)
1 while ($line = <INFILE>)
2 {
3 chomp($line);
4 if ($line =~ m/[0123456789][0123456789][0123456789][0123456789]/)
5 {
6 print "$line\n";
7 }
8 }
```

in which case the machine would respond:

```
Cheshire 1472
Durham 1541
Essex 1244
Gloucestershire 1054
Hampshire 1483
Kent 1325
Lancashire 5189
Greater London 7914
Staffordshire 1802
Warwickshire 2095
Yorkshire, West Riding 3736
```

But Perl knows the character sequence; a cumbersome expression like [0123456789] can be abbreviated as [0-9] (and similarly, [defghij] could be given as [d-j]). So line 9.4 could be reduced to:

```
if ($line =~ /[0-9][0-9][0-9][0-9]/)
```

(remember that m for “matches” can be omitted).

Better still, since the class of digits from 0 to 9 is often useful, Perl provides a backlash code \d for that class: the line can be shortened further to:

```
if ($line =~ /\d\d\d\d/)
```