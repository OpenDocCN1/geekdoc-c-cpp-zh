# FIGURE A-7 The gevents.h interface (page 14 of 14)

```
/**
 * Method: getChar
 * Usage: char ch = e.getChar();
 * ----------------------------------------------------------------------
 * Returns the character code for the key value after applying modifier
 * keys. For example, if the user types the 'a' key with the shift key
 * down, getChar will return 'A'. If the key code in the event does not
 * correspond to a character, getChar returns the null character ('\0').
 */
char getChar() const;

/**
 * Method: toString
 * Usage: string str = e.toString();
 * ----------------------------------------------------------------------
 * Converts the event to a human-readable representation of the event.
 */
std::string toString() const;
};
#endif
```