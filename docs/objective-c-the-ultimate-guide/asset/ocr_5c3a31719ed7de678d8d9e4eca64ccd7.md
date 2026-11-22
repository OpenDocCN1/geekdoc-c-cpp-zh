```
NSString *copyrightString = [NSString
getCopyRightString];
NSLog(@"Accessing Category: %@", copyrightString);

[pool drain];
return 0;
}
```

Even though any methods introduced by a category are available to all class instances and subclasses, we must import the category header file in any source code file where we want to utilize the new methods. Otherwise, you may encounter compiler warnings and failures.

Because we have a single class in our example, we haven’t included any header files; in this situation, we need to include the header files mentioned above.

# POSING IN OBJECTIVE-C

Before discussing Posing in Objective-C, it’s important to note that posing was declared deprecated in Mac OS X 10.5 and is no longer accessible for use. Those who are unconcerned about the deprecated methods can therefore skip this chapter.

A class in Objective-C can completely replace another class in a program. It is argued that the replacing class “poses as” the target class. Instead, the posing class receives all messages sent to the target class in versions that allow posing.

As shown above, the poseAsClass method in NSObject allows us to replace the existing class.

# POSING RESTRICTIONS

+   - Only one of a class’s direct or indirect superclasses is used.
+   - No new instance variables are defined in the posing class not present in the target class (though it may define or override methods).
+   - Before the posing, the target class may not have received any messages.
+   - A posing class can use super to call overridden methods, integrating the target class’s implementation.
+   - A posing class in Objective-C can override methods defined in categories.