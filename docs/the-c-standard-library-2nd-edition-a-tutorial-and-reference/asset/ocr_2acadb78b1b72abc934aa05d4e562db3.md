| regex_constants | Meaning |
|---|---|
| **Regex Grammar:** | |
| ECMAScript | Use ECMA Script grammar (default). |
| basic | Use the basic regular expression (BRE) grammar of POSIX. |
| extended | Use the extended regular expression (ERE) grammar of POSIX. |
| awk | Use the grammar of the UNIX tool awk. |
| grep | Use the grammar of the UNIX tool grep. |
| egrep | Use the grammar of the UNIX tool egrep. |
| **Other Creation Flags:** | |
| icase | Ignore case-sensitivity. |
| nosubs | Don't store subsequences in match results. |
| optimize | Optimize for matching speed rather than for regex creation speed. |
| collate | Character ranges of the form [a-b] shall be locale sensitive. |
| **Algorithm Flags:** | |
| match_not_null | An empty sequence shall not match. |
| match_not_bol | The first character shall not match the beginning-of-line (pattern ^). |
| match_not_eol | The last character shall not match the end-of-line (pattern $). |
| match_not_bow | The first character shall not match the beginning-of-word (pattern \b). |
| match_not_eow | The last character shall not match the end-of-word (pattern \b). |
| match_continuous | The expression shall match only a subsequence that begins with the first character. |
| match_any | If more than one match is possible, any match is acceptable. |
| match_prev_avail | The positions before the first character is a valid positions (ignores match_not_bol and match_not_bow). |
| **Replacement Flags:** | |
| format_default | Use default (ECMAScript) replacement syntax. |
| format_sed | Use replacement syntax of the UNIX tool sed. |
| format_first_only | Replace the first match only. |
| format_no_copy | Don't copy characters that don't match. |

# Table 14.2. Regex Constants of Namespace std::regex_constants

The goal is to find $STL$X index entries that might have one or two arguments. In addition, the entries might use lowercase or uppercase mode. So, we have to search for either of the following:

+   - A backslash followed by some characters and index (lower- or uppercase) and then the index entry surrounded by braces for something like the following:
+     `\index{STL}%`
+     `\MAININDEX{standard template library}%`
+   - A backslash followed by some characters and index (lower- or uppercase), and then the index entry and a "see also" entry surrounded by braces for something like the following:
+     `\SEEINDEX{standard template library}{STL}%`