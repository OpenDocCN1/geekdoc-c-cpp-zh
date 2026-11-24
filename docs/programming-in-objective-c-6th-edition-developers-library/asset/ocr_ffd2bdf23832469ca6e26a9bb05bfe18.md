| Method | Description |
| :--- | :--- |
| `+(instancetype) array` | Creates an empty array |
| `+(instancetype) arrayWithCapacity: size` | Creates an array with a specified initial size |
| `-(instancetype) initWithCapacity: size` | Initializes a newly allocated array with a specified initial size |
| `-(void) addObject: obj` | Adds obj to the end of the array |
| `-(void) insertObject: obj atIndex: i` | Inserts obj into element i of the array |
| `-(void) replaceObjectAtIndex: i withObject: obj` | Replaces element i of the array with obj |
| `-(void) removeObject: obj` | Removes all occurrences of obj from the array |
| `-(void) removeObjectAtIndex: i` | Removes element i from the array, moving down elements i+1 through the end of the array |
| `-(void) sortUsingSelector: (SEL) selector` | Sorts the array based on the comparison method indicated by selector |
| `-(void) sortUsingComparator: (NSComparator) block` | Sorts the array according to the comparison performed by the block block |

# Table 15.5 Common NSMutableArray Methods

# The NSValue Class

As you have seen, a Foundation collection like an array can only store objects. Therefore, you cannot store a basic data type like an int inside them. To get around this problem, you make arrays of NSNumber objects rather than arrays of ints.

You will want to store other types inside collections as you start to develop iOS applications. These types are structures, which are derived data types from the C language, and not objects. For example, you will be using a CGPoint (a typedef'd cd name) to define an (x, y) coordinate in your application. That is how you specify the origin of a rectangle, for example. In fact, a rectangle is a CGRect type, and itself is a structure containing two other structures: a CGPoint structure that defines the rectangle's origin, and a CGSize structure that defines its width and height.

The point of this discussion is for you to note that these are structures that you may want to store in a collection. You can't do that directly. The NSValue class comes to the rescue by allowing you to convert one of these structures into an object, which then allows you to store it inside a collection. The process of taking a data type like a structure and then converting it into an object is sometimes referred to as wrapping. As you might expect, the inverse process of taking an object and extracting its underlying data type is often referred to as unwrapping.

Table 15.6 shows some of the wrapper methods for converting C data types into objects and the corresponding inverse methods to unwrap the object. For more information, look at the documentation for the NSValue class.