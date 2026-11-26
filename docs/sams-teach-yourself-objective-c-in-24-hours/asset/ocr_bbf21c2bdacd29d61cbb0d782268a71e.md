```
_converter = [[Converter alloc] initWithFactor:myFactor];
NSNumber * myUnits = [NSNumber numberWithFloat:5];
NSNumber *result = [self.converter convertUnits:myUnits];
)
```

# Summary

This hour has shown you how to define a class and its methods in an implementation (.m) file. It has walked you through the details of typical debugging of new code as well as a real-life example of how your classes and methods can evolve as you work on them.

# Q&A

Q. Why is it important to consider and reconsider the keywords and method names in your method headers?

A. You want them to be clear and understandable. In addition, as you and others use your new class and its methods, you are creating brief phrases that are able to be self-documenting to a large extent. You want to avoid method and keywords that give a false impression of the method and what it does. Implying that it does more or less than what it does can lead to confusion and mistakes down the line.

Q. Can you find a potential runtime error in both convertUnits:withFactor: and units:?

A. If a value for exchangeFactor is not passed in or has not been set with the initWithFactor: method, the result is undefined.

# Workshop

# Quiz

+   1. Where does [super init] go in your override?
+   2. What do you do about warnings regarding the debug variable?

# Quiz Answers

+   1. [super init] goes at the beginning of your override.
+   2. Ignore them.