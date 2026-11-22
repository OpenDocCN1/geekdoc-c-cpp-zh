# Interface and API

# IN THIS CHAPTER

+   > Interfaces
+   > APIs

In the previous chapter, we discussed OOP's concept in Objective-C, and in this chapter, we will cover Interface and API.

# IOS IN OBJECTIVE-C

Objective-C is the programming language used in iOS development. It is an object-oriented language. Thus, individuals with experience with object-oriented programming languages will find it simple.

# IMPLEMENTATION AND INTERFACE

In Objective-C, the file where the class is declared is referred to as the interface file, and the file where the class is defined as the implementation file.

A basic interface file, MyExample.h, might look like this:

```
@interface MyClass:NSObject {
    // class-variable declared
}

// class-properties declared
// class-methods and instance-methods declared
@end
```