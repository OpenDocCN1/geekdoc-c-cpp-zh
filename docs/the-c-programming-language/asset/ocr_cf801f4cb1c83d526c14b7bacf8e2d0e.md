| Format Substitution Notation | |
|---|---|
| `$&` | The match |
| ``$` `` | The prefix |
| `$'` | The suffix |
| `$i` | The ith submatch, e.g., `$1` |
| `$ii` | The ith submatch, e.g., `$12` |
| `$$` | Not a match, the `$` character |

For an example, see §37.3.3.

The details of formatting done by `format()` are controlled by a set of options (flags):

| `regex<C,T>` Formatting Options (`regex_constants::match_flag_type`; §iso.28.5.2) | |
|---|---|
| `format_default` | Use ECMAScript (ECMA-262) rules (§iso.28.13) |
| `format_sed` | Use POSIX sed notation |
| `format_no_copy` | Copy only matches |
| `format_first_only` | Only the first occurrence of the regular expression is replaced |

# 37.3 Regular Expression Functions

The functions for applying regular expression patterns to data are `regex_search()` for searching in a sequence of characters, `regex_match()` for matching a fixed-length sequence of characters, and `regex_replace()` for doing replacement of patterns.

The details of matching are controlled by a set of options (flags):

| `regex<C,T>` Matching Options (`regex_constants::match_flag_type`; §iso.28.5.2) | |
|---|---|
| `match_not_bol` | The character `^` is not considered to mean “beginning of line” |
| `match_not_eol` | The character `$` is not considered to mean “end of line” |
| `match_not_bow` | `\b` does not match the subsequence `[first,first)` |
| `match_not_eow` | `\b` does not match the subsequence `[last,last)` |
| `match_any` | If more than one match is possible, then any match is acceptable |
| `match_not_null` | Do not match an empty sequence |
| `match_continuous` | Match only a subsequence that begins at `first` |
| `match_prev_avail` | `--first` is a valid iterator position |

# 37.3.1 `regex_match()`

To look for a pattern matching a whole sequence with a known length, such as a line of text, use `regex_match()`: