```
string == [char]
mtype == string
regtype == (mtype, char)
reglist == [regtype]

lex :: string -> reglist

lex [] = []

lex ('\\' : ch : '*' : rest)
  = ("ZERO-MORE", ch) : lex rest
  || note the two char '\\'
  || is treated as the single char '\\'
lex ('\\' : ch : rest) = ("ONCE", ch) : lex rest
lex ('\\' : []) = (["ONCE", '\\':[]])
lex (ch : '*' : rest) = ("ZERO_MORE", ch) : lex rest
lex (ch : rest) = ("ONCE", ch) : lex rest
```

# 3.9.3 Redesign of startswish

# Matching strategy

Incorporating ZERO_MORE match-types into the startswith function requires the careful consideration of two additional factors:

+   1. Each element of the regular expression list may be either a ONCE match-type or a ZERO_MORE match-type. It is necessary to treat them separately because they lead to different inductive hypotheses.

+   2. There are many possible sub-lines within a line that can match a regular expression, especially one involving a ZERO_MORE match-type; for example, A*A matches both A and AAAAAAAAAA. In order to continue the design, it is necessary to adopt a strategy to deal with all possibilities in a consistent manner. The most common strategies are:

+   (a) Look for the shortest possible match; for example, to match the regular expression A*A it is only necessary to inspect the first character in the string AAAAAAA. (Notice, however, that matching A*B against AAAAAAAB still requires the inspection of the entire second string.)

+   (b) Look for the longest possible match; for example, to match the regular expression A*A it is necessary to inspect all of the characters in the string AAAAAAA.