| Method | Description |
| :--- | :--- |
| `+(instancetype) stringWithContentsOfFile: path encoding: enc error: err` | Creates a new string and sets it to the `path` contents of a file specified by `path` using character encoding `enc`, returning error in `err` if non-nil |
| `+(instancetype) stringWithContentsOfURL: url encoding: enc error: err` | Creates a new string and sets it to the contents of `url` using character encoding `enc`, returning error in `err` if non-nil |
| `+(instancetype) string` | Creates a new empty string |
| `+(instancetype) stringWithString: nsstring` | Creates a new string, setting it to `nsstring` |
| `+(NSString *) stringWithFormat: format, arg1, arg2, arg3 ...` | Creates a new string according to the specified `format` and arguments `arg1, arg2, arg3 ...` |
| `-(instancetype) initWithString: nsstring` | Sets a newly allocated string to `nsstring` |
| `-(instancetype) initWithContentsOfFile: path encoding: enc error: err` | Sets a string to the contents of a file specified by `path` |
| `-(instancetype) initWithContentsOfURL: url encoding: enc error: err` | Sets a string to the contents of `url` (`NSURL *`) `url` using character encoding `enc`, returning error in `err` if non-nil |
| `-(NSUInteger) length` | Returns the number of characters in the string |
| `-(unichar) characterAtIndex: i` | Returns the Unicode character at index `i` |
| `-(NSString *) substringFromIndex: i` | Returns a substring from the character at `i` to the end |