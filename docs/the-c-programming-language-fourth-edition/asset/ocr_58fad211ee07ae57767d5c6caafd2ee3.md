# extended

The regular expression grammar is the one used by extended regular expressions in POSIX

# awk

The regular expression grammar is the one used by POSIX awk

# grep

The regular expression grammar is the one used by POSIX grep

# egrep

The regular expression grammar is the one used by POSIX grep -E

Use the default unless you have a good reason not to. Good reasons include a large body of existing regular expressions in a non-default notation.

A regex object can be constructed from a string or similar sequence of characters: ptg10564057

# basic_regex<C,Tr> Constructors (§iso.28.8.2)

basic_regex r {};

Default constructor: an empty pattern;

flags set to regex_constants::ECMAScript

basic_regex r {x,flags}; x can be a basic_regex, a string, a C-style string, or an initializer_list<value_type>

with the notation defined by flags; explicit

basic_regex r {x}; basic_regex{x,reg