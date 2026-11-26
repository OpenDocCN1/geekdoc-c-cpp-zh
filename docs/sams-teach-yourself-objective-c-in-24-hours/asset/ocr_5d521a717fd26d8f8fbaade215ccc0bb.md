If you are working with an instance that is declared as a superclass (UIView, for example) and you know that it is a particular subclass, you can cast it to the subclass. For example, if you have instance variables defined as

```
UIView *myView;
UITextView *myTextView;
```

you can cast and assign a myView object to myTextView, as follows, providing that the actual instance is, indeed, an UITextView:

```
myTextView = (UITextView*)myView;
```

# Managing Instance Variable Visibility

As is the case in many object-oriented programming languages, you can restrict the visibility of a variable. Your three choices are the following:

+   - **Protected**—The variable is visible to methods of the class in which it is declared as well as to methods in subclasses of that class. This is the default value.
+   - **Private**—The variable is visible only to methods of the class in which it is declared.
+   - **Public**—The variable is visible to all methods. This is very rarely used because it destroys the notion of encapsulation. Anyone could access this method.

Applying these visibility rules, you can have an interface such as the following:

```
@interface CurrencyConverter : NSObject {
@public
NSString *dataSourceCopyrightString;

@private
NSDate *lastDataSourceUpdate;

@protected
float rate;
float amount;
float result;
}
```

Putting those rules together, you can see that the only variable that is always available is a copyright string. The underlying date of the source is restricted to members of the class. The floats that a client might be expected to access are protected. This is not an uncommon strategy.