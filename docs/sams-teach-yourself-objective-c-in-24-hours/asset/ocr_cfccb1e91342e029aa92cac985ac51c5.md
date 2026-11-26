# TIP

# Copying and Pasting Method Declarations and implementations

If you have a method declaration such as

```
- (id)initWithBool:(BOOL)value;
```

you can copy and paste it into your implementation. Delete the final semicolon and type a single open brace. When you press Return, Xcode adds a blank line and a closing brace. You can now start to write the code.

```
- (id)initWithBool:(BOOL)value {
}
```

# Exploring the Method Declaration

Look closely at a method declaration to understand its three basic components. This is a method declaration that has been used previously in this hour and one that is frequently used by programmers:

```
- (id)numberWithBool:(BOOL)value;
```

After the instance/class indicator, the components are the following:

+   - Return value—just as with C functions, each method can return a result (in fact, all methods return a result, as you see later in this section). The result is a single value, but it can be a collection object such as NSDictionary or NSArray, which can contain multiple values within the single object.

+   - Method name—This is a standard Objective-C identifier. Naming standards for methods are described in this section.

+   - Arguments—There can be zero or more of these. As with C functions, you can end the list with an ellipsis (...) to indicate a variable number of arguments (this is called a variadic method or function). That style is rarely used today in Objective-C, and it is not discussed in this book.

# Return Value

Every method returns the same type of value: an id. This is a pointer to an object—any object. (Note that you don’t use an asterisk with the id type.) Standard practice is to cast the result of a method to a more specific value using the standard casting syntax. For example, consider this class method:

```
+ (NSNumber *)numberWithBool:(BOOL)value;
```