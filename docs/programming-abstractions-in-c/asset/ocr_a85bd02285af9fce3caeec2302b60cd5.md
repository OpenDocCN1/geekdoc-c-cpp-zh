# FIGURE 18-2 Interface for the Set class (continued)

```
/* Method: size
 * Usage: count = set.size();
 * --------------------------
 * Returns the number of elements in this set.
 */
int size() const;

/* Method: isEmpty
 * Usage: if (set.isEmpty()) . . .
 * -------------------------------
 * Returns true if this set contains no elements.
 */
bool isEmpty() const;

/* Method: add
 * Usage: set.add(value);
 * ----------------------
 * Adds an element to this set, if it was not already there.  For
 * compatibility with the STL set class, this method is also exported as
 * insert.
 */
void add(const ValueType & value);
void insert(const ValueType & value);

/* Method: remove
 * Usage: set.remove(value);
 * -------------------------
 * Removes an element from this set.  If the value was not contained in the
 * set, no error is generated and the set remains unchanged.
 */
void remove(const ValueType & value);

/* Method: contains
 * Usage: if (set.contains(value)) . . .
 * -------------------------------------
 * Returns true if the specified value is in this set.
 */
bool contains(const ValueType & value) const;
```