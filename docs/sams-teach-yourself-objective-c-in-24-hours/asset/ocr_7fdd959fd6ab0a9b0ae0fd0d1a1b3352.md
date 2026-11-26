# Reviewing Method Syntax

As you have seen, the basic syntax for a method declaration consists of two basic parts followed, as always with a declaration, by a semicolon. The two parts are the instance/class indicator and the method header itself.

# Distinguishing Between Class and Instance Methods

The first character indicates if this is a class instance (+) or a method instance (-). Class instances are called using the class name rather than a specific instance. They often are used as factory methods to create new instances of the class. In many cases, these new instances represent a conversion from other classes (or even basic types) to the class.

For example, NSNumber has class methods that return new instances of NSNumber based on values that are passed in. Here is a commonly used method:

```
+ (NSNumber *)numberWithBool:(BOOL)value;
```

You pass in a BOOL and receive a new instance of NSNumber. You perform this method from an implementation file by using the following:

```
NSNumber *myNumber = [NSNumber numberWithBool: YES];
```

A more common invocation would use a variable for the argument:

```
BOOL myBool = YES;
NSNumber *myNumber = [NSNumber numberWithBool: myBool];
```

An instance method is declared with a - at the beginning. Most init methods initialize an already-created instance and set the appropriate values, as follows:

```
- (id)initWithBool:(BOOL)value;
```

The difference between the instance method and the class method is that you must have created the instance first. Thus, you need both of these lines of code:

```
myNumber = [NSNumber alloc];
[myNumber initWithBool: myBool];
```

As shown previously, you can combine these two lines of code into one:

```
myNumber = [[NSNumber alloc] initWithBool: myBool];
```