appropriate message calls, and the returned values are handed off to `NSLog` to be displayed.
Suppose that you now need to work with squares. You could define a new class called `Square` and
define similar methods in it as in your `Rectangle` class. Alternately, you could recognize the fact
that a square is just a special case of a rectangle whose width and height just happen to be the same.
Thus, an easy way to handle this is to make a new class called `Square` and have it be a subclass of
`Rectangle`. For now, the only methods you might want to add would be to set the side of the square
to a particular value and retrieve that value. Program 8.3 shows the interface and implementation files
for your new `Square` class.

# Program 8.3 Square.h Interface File

```
#import "Rectangle.h"

@interface Square: Rectangle

- (void) setSide: (int) s;
- (int) side;

@end
```

# Program 8.3 Square.m Implementation File

Click here to view code image

```
#import "Square.h"

@implementation Square: Rectangle

- (void) setSide: (int) s
{
    [self setWidth: s andHeight: s];
}

- (int) side
{
    return self.width;
}

@end
```

Notice what you did here. You defined your `Square` class to be a subclass of `Rectangle`, which is declared in the header file `Rectangle.h`. You didn't need to add any instance variables here,
but you did add new methods called `setSide:` and `side`. Note that the `side` method does not
have direct access to the `Rectangle`'s width instance variable; it's private and therefore not
accessible by the `Square` class. However, the getter method `is` inherited from the parent class and
can be used to access the value of the width. You'll recall that writing the expression

self.width

is equivalent to writing

[self width]