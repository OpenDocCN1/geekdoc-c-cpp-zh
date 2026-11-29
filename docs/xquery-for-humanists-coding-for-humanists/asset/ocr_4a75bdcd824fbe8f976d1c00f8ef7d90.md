contain either "memory" or "love" or both terms using the ftor operator:
$lines[]. contains text ("memory" ftor "love")]. We can identify lines with both "truth" and "cruel" with $lines[]. contains
text ("truth" ftand "cruel")].

The ftnot operator eliminates matches with particular terms. We
might look for lines that contain the term "in" but not "world" (to avoid
returning the repeating title line): $lines[]. contains text (ftnot
"world" ftand "in")]. XQuery Full Text also allows you to perform
a slightly more flexible search: searching for a term while excluding
cases when it appears in certain phrases. To perform this kind of search,
which the recommendation calls a mild-not selection, we use the not
in operator. We could thus rewrite our example above as $lines[].
contains text ("in" not in "in the world")]. This not in
operator also passes through matches that ftnot would have
filtered out—for instance, lines that use "in" without the term "world". This is, as
you might guess, the reason this version of the negation operator is called
"mild-not."

It's possible to compose these logical operators together to form
complex Boolean searches. When composing Boolean searches, make sure
to use parentheses to associate terms correctly. There's a big difference,
for instance, between the search $lines[]. contains text ("in"
not in "in the world") ftand ("end ftor "light")] and
this search: $lines[]. contains text ("in" not in "in
the world") ftand "end" ftor "light"]. The first returns one line but
the second returns two. Failure to use parentheses to indicate the correct
order of precedence can easily lead to unexpected search results.

Now that we understand how to use logical full-text operators, let's
try out our first positional filter. The ordered selection filter allows you to
specify whether the terms in your search must appear in the order you use
them or can appear in any order. The default is unordered, so if you search
for "thing" and "best" in any line, $lines[]. contains text
("thing" ftand "best"), the expression returns true (). However, if you
specify the ordered selection filter with the ordered keyword, it returns
false (): $lines[]. contains text ("thing" ftand "best") ordered.
This is because there is no line in which "thing" appears before
"best" in the poem. However, if we try the same search over the poem as a