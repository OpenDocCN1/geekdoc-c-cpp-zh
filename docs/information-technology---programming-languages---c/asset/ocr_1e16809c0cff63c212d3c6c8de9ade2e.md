```
preprocessing-op-or-punc: one of
{ } [ ] # ## ( ) : ; ...
< : > <% %> %: %:%: ; : ...
new delete * / : . * . & / ~
! - % << >> += -= *= /= %=
<= >= == << >> == !=
& = | = ^ =
<<= >>=
->* ->
and and_eq bitand bitor compl not not_eq
or or_eq xor xor_eq
```

# literal:

+   - integer-literal
+   - character-literal
+   - floating-literal
+   - string-literal
+   - boolean-literal
+   - pointer-literal
+   - user-defined-literal

# integer-literal:

+   - decimal-literal integer-suffix_opt
+   - octal-literal integer-suffix_opt
+   - hexadecimal-literal integer-suffix_opt

# decimal-literal:

+   - nonzero-digit
+   - decimal-literal digit

# octal-literal:

+   - 0
+   - octal-literal octal-digit

# hexadecimal-literal:

+   - 0x hexadecimal-digit
+   - 0X hexadecimal-digit
+   - hexadecimal-literal hexadecimal-digit

# nonzero-digit:

+   one of 1 2 3 4 5 6 7 8 9

# octal-digit:

+   one of 0 1 2 3 4 5 6 7

# hexadecimal-digit:

+   - one of 0 1 2 3 4 5 6 7 8 9
+   - a b c d e f
+   - A B C D E F

# integer-suffix:

+   - unsigned-suffix long-suffix_opt
+   - unsigned-suffix long-long-suffix_opt
+   - long-suffix unsigned-suffix_opt
+   - long-long-suffix unsigned-suffix_opt

# unsigned-suffix:

+   one of u U

# long-suffix:

+   one of l L

# long-long-suffix:

+   one of ll LL

# § A.2