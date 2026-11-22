# Metasequences

Metasequences are characters combined with backslashes, like those in Table E-3. The backslash strips the special nature of other metacharacters, like parentheses or a . (dot). They also add metacharacteristics to ordinary characters like the < (less than symbol) or > (greater than symbol) in some programming languages.

NOTE Oracle Database 11g and 12c don't support the \< (word beginning) and \> (word ending) metasequences. This means you may need to leverage the LTRIM and RTRIM functions.

| Metasequence | Name | Type | Description |
|---|---|---|---|
| \n | backreference | POSIX | Matches the nth preceding subexpression. You raise an ORA-12727 when the backreference exceeds the number of subexpressions. Oracle Database 12c requires you to enclose all subexpressions in parentheses. |
| \d | digit | Perl | Equal to the portable character class [[:digit:]], matches any digit. |
| \D | nondigit | Perl | Equal to the portable character class [[:^digit:]], matches any nondigit. |
| \w | word character | Perl | Equal to the portable character class [[:alnum:]], matches any word character. |
| \W | nonword character | Perl | Equal to the portable character class [^[:alnum:]], matches any nonword character. |
| \s | whitespace character | Perl | Equal to the portable character class [[:space:]], matches any whitespace character. |
| \S | nonwhitespace character | Perl | Equal to the portable character class [^[:space:]], matches any nonwhitespace character. |
| \A | beginning of string | Perl | Matches the beginning of a new string. It does not find the beginning of new lines when you enable multiple-line searches with the match_type flag (covered in the “REGEXP_COUNT Function” section later in the appendix). |
| \Z | end of string | Perl | Matches the end of a new string. Like the \A metasequence, it does not find the end of lines when you enable multiple-line searches. |
| \z | end of string | Perl | Matches the end of a new string regardless of how you’ve set the match_type_flag value. |