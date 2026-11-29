Naturally, classification of characters depends on the alphabet used. Consequently, a facet ctype is provided to represent character classification in a locale.

The character classes are described by an enumeration called mask: ptg10564057

```
class ctype_base {
public:
enum mask {
// the actual values are implementation-defined
space = 1,
// whitespace (in "C" locale: ' ', '\n', '\t', ...)
print = 1<<1,
// printing characters
cntrl = 1<<2,
// control characters
upper = 1<<3,
// uppercase characters
lower = 1<<4,
// lowercase characters
alpha = 1<<5,
// alphabetic characters
```