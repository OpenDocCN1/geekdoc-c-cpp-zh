# FIGURE A-27 The tokenscanner.h interface (page 3 of 6)

```
/* Method: saveToken
 * Usage: scanner.saveToken(token);
 *
 * Pushes the specified token back into this scanner's input stream. On
 * the next call to nextToken, the scanner will return the saved token
 * without reading any additional characters from the token stream.
 */
void saveToken(string token);
```

```
/* Method: ignoreWhitespace()
 * Usage: scanner.ignoreWhitespace();
 *
 * Tells the scanner to ignore whitespace characters. By default, the
 * nextToken method treats whitespace characters (typically spaces and
 * tabs) just like any other punctuation mark and returns them as
 * single-character tokens. Calling
 *
 * scanner.ignoreWhitespace();
 *
 * changes this behavior so that the scanner ignore whitespace characters.
 */
void ignoreWhitespace();
```

```
/* Method: ignoreComments
 * Usage: scanner.ignoreComments();
 *
 * Tells the scanner to ignore comments. The scanner package recognizes
 * both the slash-star and slash-slash comment format from the C-based
 * family of languages. Calling
 *
 * scanner.ignoreComments();
 *
 * sets the parser to ignore comments.
 */
void ignoreComments();
```