```
bitset<bits>& bitset<bits>::reset (size_t idx)
```

+   * Resets the bit at position idx to false.
+   * Returns the modified bitset.
+   * Throws out_of_range if idx >= size().

```
bitset<bits>& bitset<bits>::flip ()
```

+   * Toggles all bits (sets unset bits and vice versa).
+   * Returns the modified bitset.

```
bitset<bits>& bitset<bits>::flip (size_t idx)
```

+   * Toggles the bit at position idx.
+   * Returns the modified bitset.
+   * Throws out_of_range if idx >= size().

```
bitset<bits>& bitset<bits>::operator~= (const bitset<bits>& bits)
```

+   * The bitwise exclusive-OR operator.
+   * Toggles the value of all bits that are set in bits and leaves all other bits unchanged.
+   * Returns the modified bitset.

```
bitset<bits>& bitset<bits>::operator|= (const bitset<bits>& bits)
```

+   * The bitwise OR operator.
+   * Sets all bits that are set in bits and leaves all other bits unchanged.
+   * Returns the modified bitset.

```
bitset<bits>& bitset<bits>::operator&= (const bitset<bits>& bits)
```

+   * The bitwise AND operator.
+   * Resets all bits that are not set in bits and leaves all other bits unchanged.
+   * Returns the modified bitset.

```
bitset<bits>& bitset<bits>::operator<<= (size_t num)
```

+   * Shifts all bits by num positions to the left.
+   * Returns the modified bitset.
+   * The lowest num bits are set to false.

```
bitset<bits>& bitset<bits>::operator>>= (size_t num)
```

+   * Shifts all bits by num positions to the right.
+   * Returns the modified bitset.
+   * The highest num bits are set to false.