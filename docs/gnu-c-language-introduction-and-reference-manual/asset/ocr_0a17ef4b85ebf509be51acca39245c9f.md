# *statements*
break;

If the switch statement has no default: label, then it does nothing when the value matches none of the cases.

The brace-group inside the switch statement is a block, and you can declare variables with that scope just as in any other block (see Section 19.4 [Blocks], page 103). However, initializers in these declarations won't necessarily be executed every time the switch statement runs, so it is best to avoid giving them initializers.

break; inside a switch statement exits immediately from the switch statement. See Section 19.6.3 [break Statement], page 105.

If there is no break; at the end of the code for a case, execution continues into the code for the following case. This happens more often by mistake than intentionally, but since this feature is used in real code, we cannot eliminate it.

**Warning:** When one case is intended to fall through to the next, write a comment like 'falls through' to say it's intentional. That way, other programmers won't assume it was an error and "fix" it erroneously.

Consecutive case statements could, pedantically, be considered an instance of falling through, but we don't consider or treat them that way because they won't confuse anyone.

# 19.8 Example of switch

Here's an example of using the switch statement to distinguish among characters:

```
struct vp { int vowels, punct; };

struct vp
count_vowels_and_punct (char *string)
{
  int c;
  int vowels = 0;
  int punct = 0;
  /* Don't change the parameter itself.  */
  /* That helps in debugging.  */
  char *p = string;
  struct vp value;

  while (c = *p++)
    switch (c)
      {
      case 'y':
      case 'Y':
        /* We assume y_is_consonant will check surrounding
           letters to determine whether this y is a vowel.  */
        if (y_is_consonant (p - 1))
          break;

      /* Falls through  */
```