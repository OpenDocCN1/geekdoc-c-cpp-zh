# Table 138 — syntax_option_type effects

| Element | Effect(s) if set |
|---|---|
| icase | Specifies that matching of regular expressions against a character container sequence shall be performed without regard to case. |
| nosubs | Specifies that when a regular expression is matched against a character container sequence, no sub-expression matches shall be stored in the supplied match_results structure. |
| optimize | Specifies that the regular expression engine should pay more attention to the speed with which regular expressions are matched, and less to the speed with which regular expression objects are constructed. Otherwise it has no detectable effect on the program output. |
| collate | Specifies that character ranges of the form "[a-b]" shall be locale sensitive. |
| ECMAScript | Specifies that the grammar recognized by the regular expression engine shall be that used by ECMAScript in ECMA-262, as modified in 28.13. |
| basic | Specifies that the grammar recognized by the regular expression engine shall be that used by basic regular expressions in POSIX, Base Definitions and Headers, Section 9, Regular Expressions. |
| extended | Specifies that the grammar recognized by the regular expression engine shall be that used by extended regular expressions in POSIX, Base Definitions and Headers, Section 9, Regular Expressions. |
| awk | Specifies that the grammar recognized by the regular expression engine shall be that used by the utility awk in POSIX. |
| grep | Specifies that the grammar recognized by the regular expression engine shall be that used by the utility grep in POSIX. |
| egrep | Specifies that the grammar recognized by the regular expression engine shall be that used by the utility grep when given the -E option in POSIX. |

# Table 139 — regex_constants::match_flag_type effects when obtaining a match against a character container sequence [first, last).

| Element | Effect(s) if set |
|---|---|
| match_not_bol | The first character in the sequence [first,last) shall be treated as though it is not at the beginning of a line, so the character `^` in the regular expression shall not match [first,first). |
| match_not_eol | The last character in the sequence [first,last) shall be treated as though it is not at the end of a line, so the character `$` in the regular expression shall not match [last,last). |
| match_not_bow | The expression `\b` shall not match the sub-sequence [first,first). |
| match_not_eow | The expression `\b` shall not match the sub-sequence [last,last). |
| match_any | If more than one match is possible then any match is an acceptable result. |
| match_not_null | The expression shall not match an empty sequence. |
| match_continuous | The expression shall only match a sub-sequence that begins at first. |
| match_prev_avail | --first is a valid iterator position. When this flag is set the flags match_not_bol and match_not_bow shall be ignored by the regular expression algorithms 28.11 and iterators 28.12. |