# FIGURE 12-1 Interface for the CharStack class (continued)

```
/* Method: isEmpty
 * Usage: if (cstk.isEmpty()) . . .
 * Returns true if this stack contains no characters.
 */
bool isEmpty();

/* Method: clear
 * Usage: cstk.clear();
 * Removes all characters from this stack.
 */
void clear();

/* Method: push
 * Usage: cstk.push(ch);
 * Pushes the character ch onto this stack.
 */
void push(char ch);

/* Method: pop
 * Usage: char ch = cstk.pop();
 * Removes the top character from this stack and returns it.
 */
char pop();

/* Method: peek
 * Usage: char ch = cstk.peek();
 * Returns the value of top character from this stack without
 * removing it. Raises an error if called on an empty stack.
 */
char peek();

#include "charstackpriv.h"

};
#endif
```