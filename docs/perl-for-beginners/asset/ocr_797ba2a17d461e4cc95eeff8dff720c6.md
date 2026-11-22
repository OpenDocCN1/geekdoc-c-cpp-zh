Here, for instance, is an example of pattern matching which finds, within a string containing names of French towns separated by whitespace, a town name which contains the same pair of adjacent vowels at two separate points in the name:

```
(11)
1      $towns = "Paris Poitiers Bordeaux Toulouse Lyons Marseilles";
2      if ($towns =~ /(\s|^)(\S*([aeiou][aeiou])\S*\3\S*)(\s|$)/)
3      {
4          print "$2\n$3\n";
5      }
```

Toulouse
ou

The second word in the string, “Poitiers,” contains two pairs of adjacent vowels, but different pairs; the use of \3 in the pattern-match means that only the fourth word, “Toulouse”, with the same vowel-pair “ou” in two places, fits the pattern.

The pattern in 11.2 takes a bit of unpicking.

First, since the $towns string uses whitespace to separate names but does not have whitespace at beginning or end, in order to ensure that every name including the first and the last is tested we need to specify that the substrings examined are preceded either by whitespace or beginning-of-line, i.e. (\s|^), and followed either by whitespace or end-of-line, i.e. (\s|$). These are cases of round brackets which are included in the pattern purely to delimit alternatives: they are respectively the first and fourth pair of round brackets in 11.2, but no use is made of the codes $1 and $4.

Between these two pairs of round brackets is the sequence:

```
(\S*([aeiou][aeiou])\S*\3\S*)
```

This looks for a continuous sequence of black characters, containing a pair of vowels at some point and the same pair of vowels at a later point. Notice that this segment of line 11.2 has one pair of round brackets nested inside another pair. The numbering reflects the sequential order of the opening brackets, so the outer brackets surrounding the entire segment are pair 2 (pair 1 was (\s|^), remember), and the internal brackets round [aeiou][aeiou] are pair 3. Hence, within the pattern, \3 refers back to whatever [aeiou][aeiou] matched (and later, outside the pattern, in line 11.4 $2 and $3 refer respectively to the whole word, and to that vowel-pair).