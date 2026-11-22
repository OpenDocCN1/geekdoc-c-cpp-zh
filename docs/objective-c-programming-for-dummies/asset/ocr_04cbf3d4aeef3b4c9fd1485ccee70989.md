+   5. Enter the name Budget Object in the Product Name field, select Foundation from the Type drop-down menu, and select the check box Use Automatic Reference Counting; then click Next.
+   Xcode displays a standard Save sheet.

+   6. Choose a Save location (the desktop works just fine) and then click Save.

After you click Save, Xcode creates the project and opens the project window. For more information on the project window, see Chapter 2.

+   7. Start with an empty main function.

I cover this in Chapter 4. You need to delete all the statements in main except for return 0; so that you end up with a main function that looks like this:

```
#import <Foundation/Foundation.h>

int main (int argc, const char * argv[]) {
    return 0;
}
```

# Declaring the class interface

The purpose of the class interface is to give users of a class the information they need to work with the class. The declaration of a class interface begins with the compiler directive @interface and ends with the directive @end. (All Objective-C compiler directives begin with @.) You can see this here:

```
@interface ClassName : ItsSuperclass {
    instance variable declarations
}
method declarations
@end
```

In the interface, you specify the following:

+   The class's name and superclass:
+   @interface ClassName : ItsSuperclass {

A class can be based on another class called its superclass, and it inherits all the methods and instance variables of that class. I explain inheritance in Chapter 10. For now just follow along.