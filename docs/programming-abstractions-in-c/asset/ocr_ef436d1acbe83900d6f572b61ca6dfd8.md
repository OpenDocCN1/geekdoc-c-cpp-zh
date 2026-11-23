# FIGURE A-27 The tokenscanner.h interface (page 4 of 6)

```
/* Method: scanNumbers
 * Usage: scanner.scanNumbers();
 *
 * Controls how the scanner treats tokens that begin with a digit.  By
 * default, the nextToken method treats numbers and letters identically and
 * therefore does not provide any special processing for numbers.  Calling
 *
 *     scanner.scanNumbers();
 *
 * changes this behavior so that nextToken returns the longest substring
 * that can be interpreted as a real number.
 */
void scanNumbers();
```

```
/* Method: scanStrings
 * Usage: scanner.scanStrings();
 *
 * Controls how the scanner treats tokens enclosed in quotation marks.  By
 * default, quotation marks (either single or double) are treated just like
 * any other punctuation character.  Calling
 *
 *     scanner.scanStrings();
 *
 * changes this assumption so that nextToken returns a single token
 * consisting of all characters through the matching quotation mark.  The
 * quotation marks are returned as part of the scanned token so that
 * clients can differentiate strings from other token types.
 */
void scanStrings();
```

```
/* Method: addWordCharacters
 * Usage: scanner.addWordCharacters(str);
 *
 * Adds the characters in str to the set of characters legal in a word.
 * For example, calling addWordCharacters("_") adds the underscore to the
 * set of word characters.
 */
void addWordCharacters(std::string str);
```