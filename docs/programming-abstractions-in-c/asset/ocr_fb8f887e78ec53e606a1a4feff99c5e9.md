# FIGURE A-16 The map.h interface (page 3 of 3)

```
/* Method: clear
 * Usage: map.clear();
 * ------------------
 * Removes all entries from this map.
 */
void clear();

/* Operator: []
 * Usage: map[key]
 * --------------
 * Selects the value associated with key.  This syntax makes it easy to
 * think of a map as an "associative array" indexed by the key type.  If
 * key is already present in the map, this function returns a reference to
 * its associated value.  If key is not present in the map, a new entry is
 * created whose value is set to the default for the value type.
 */
ValueType & operator[](KeyType key);

/* Macro: foreach
 * Usage: foreach (KeyType key in map) . . .
 * ------------------------------------------
 * Iterates over the keys in the map.  The keys are processed in ascending
 * order, as defined by the comparison function.
 */
/* The foreach macro is defined in foreach.h */

#include "private/mappriv.h"
};

#include "private/mapimpl.cpp"

#endif
```