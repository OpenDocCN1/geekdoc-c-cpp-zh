```
- (NSString *)stringByReplacingOccurrencesOfString:(NSString *)target withString:(NSString *)replacement {
    return nil;
}
```

Always leave a space between the – or + and the return type (void in this case). A space should never separate the return type and method name.
A space should never use before or after a colon. There should always be
a space between the class and the * if the argument type is a pointer.
Always provide a space between the method’s finish and the opening
bracket. The initial bracket should never appear on the line after it.
Between methods, there should always be two new lines. This corresponds
to several Xcode templates (though they vary somewhat) and improves
readability.

# Pragma Mark and Implementation Organization

An example of a UIView:

```
#pragma mark - NSObject
- (void)dealloc {
    // Release...
    [super dealloc];
}

#pragma mark - UIView
- (id)layoutSubviews {
    // Stuff...
}

- (void)drawRect:(CGRect)rect {
    // Drawing-code
}
```

Methods should group by inheritance. If some UIResponder methods
were utilized in the preceding example, they should be placed between
the NSObject and UIView methods because that is where they fall in the
inheritance chain.

# Control Structures

After the control structure, there should always be a space (i.e., if,
else, etc.).