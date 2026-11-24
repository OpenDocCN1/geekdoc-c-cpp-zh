# Scope Revisited

You can influence the scope of the variables in your program in several ways. You can do this with instance variables as well as with normal variables defined either outside or inside functions. In the following discussion, we use the term _module_ to refer to any number of method or function definitions contained within a single source file.

# Directives for Controlling Instance Variable Scope

You know by now that instance variables have scope that is limited to the instance methods defined for the class. So any instance method can access its instance variables directly by name, without having to do anything special.

You also know that instance variables are inherited by a subclass. Inherited instance variables can also be accessed directly by name from within any method defined in that subclass. Again, this is without having to do anything special.

You can put four directives in front of your instance variables when they are declared in the interface section, to more precisely control their scope:

+   - @protected—Methods defined in the class and any subclasses can directly access the instance variables that follow. This is the default case.
+   - @private—Methods defined in the class can directly access the instance variables that follow, but subclasses cannot.
+   - @public—Methods defined in the class and any other classes or modules can directly access the instance variables that follow.
+   - @package—For 64-bit images, the instance variable can be accessed anywhere within the image that implements the class.

If you wanted to define a class called Printer that kept two instance variables, called pageCount and tonerLevel, private, and was accessible only by methods in the Printer class, you might use an interface section that looks like this:

```
@interface Printer: NSObject
{
@private
    int pageCount;
    int tonerLevel;
@protected
    /* other instance variables
}
...
@end
```

Anyone subclassing Printer would be incapable of accessing these two instance variables because they were made private.

These special directives act like "switches"; all variables that appear after one of these directives (until the right curly brace that marks the end of the variable declarations) have