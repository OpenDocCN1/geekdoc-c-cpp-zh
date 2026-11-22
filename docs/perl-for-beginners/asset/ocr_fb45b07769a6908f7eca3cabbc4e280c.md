Line 12.15 modifies the $population string by adding ,000 to the end. This doesn't have to be done via pattern-matching; it could equally well be achieved via the concatenation operator:

```
$population .= ",000";
```

I chose to use the substitution construction simply because we have been discussing pattern matching, so I appended material by looking for the pattern “end of string”. But notice that $ for “end of string” is meaningful only within the pattern section of an s/.../.../ construction. We cannot use it in the replacement section; the end of a string is not a separate item which is inserted as part of a replacement, it is a position which results from making a replacement. If we had written the replacement section as /,000$/, Perl would have given an error message.

If $population is now a number of at least seven figures, a further comma needs to be inserted before the sixth digit from the end; 12.16 looks for the pattern “digit – three digits – comma” and inserts a comma after the first digit.

Line 12.17 prints the line to the newly-created output file in the desired format; when a print statement contains a filehandle before the material to be “printed”, it is sent to the relevant file rather than displayed on the screen.

![](bbox=[0.116, 0.5, 0.93, 0.9])