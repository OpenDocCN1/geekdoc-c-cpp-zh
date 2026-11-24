# Where Are All Those Objects Going?

Programs 15.4 and 15.5 deal with various `NSString` and `NSMutableString` methods and return. As discussed at the beginning of this chapter, you are not responsible for releasing the memory these objects use; the objects’ creators are. Presumably, the creators have added all these objects to the autorelease pool, and the objects will be freed when the pool is released. However, be aware that if you are developing a program that creates a lot of temporary objects, the memory these objects use can accumulate. In such cases, you might need to adopt different strategies that allow for memory to be released during your program’s execution, not just at the end. Chapter 17 describes this concept. For now, just realize that these objects take up memory that can expand as your program executes.

The `NSString` class contains more than 100 methods that can work with immutable string objects. Table 15.2 summarizes some of the more commonly used ones, and Table 15.3 lists some of the additional methods that the `NSMutableString` class provides. Some other `NSString` methods (such as working with pathnames and reading the contents of a file into a string) are introduced to you throughout the remainder of this book.

In Tables 15.2, 15.3, and 15.4, `url` is an `NSURL` object specifying the path to a file, `nstring` is an `NSString` object, `is` an `NSUInteger` value representing a valid character number in a string, `enc` is an `NSStringEncoding` object that specifies the character encoding, `err` is an `NSError` object that describes an error if one occurs, `size` and `opts` are `NSUInteger`, and `range` is an `NSRange` object indicating a valid range of characters within a string.

Table 15.2 Common NSString Methods

| Method | Description |
| :--- | :--- |
| `+(id) stringWithContentsOfFile: path encoding: enc error: err` | Creates a new string and sets it to the contents of a file specified by *path* using character encoding *enc*, returning error in *err* if non-nil |
| `+(id) stringWithContentsOfURL: url encoding: enc error: err` | Creates a new string and sets it to the contents of *url* using character encoding *enc*, returning error in *err* if non-nil |
| `+(id) string` | Creates a new empty string |
| `+(id) stringWithString: nstring` | Creates a new string, setting it to *nstring* |
| `-(id) initWithString: nstring` | Sets a newly allocated string to *nstring* |
| `-(id) initWithContentsOfFile: path encoding: enc error: err` | Sets a string to the contents of a file specified by *path* |