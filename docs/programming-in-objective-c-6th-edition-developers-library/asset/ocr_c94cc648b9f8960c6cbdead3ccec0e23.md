Click here to view code image

```
subRange = [str1 rangeOfString: @"string A"];
```

assigns the NSRange structure returned by the method to the NSRange variable subRange. Be sure to remember that subRange is not an object variable, but a structure variable. (The declaration for subRange in the program also does not contain an asterisk; that is often a good clue that you are not dealing with an object. A notable exception is the id type.) You can retrieve its members by using the structure member operator dot (.). So, the expression subRange.location gives the value of the location member of the structure, and subRange.length gives the length member. These values are passed to the NSLog function to be displayed.

# Mutable Strings

You can use the NSMutableString class to create string objects whose characters can be changed. Because this class is a subclass of NSString, you can use all of NSString’s methods as well.

When we speak of mutable versus immutable string objects, we are talking about changing the actual characters within the string. Either a mutable or an immutable string object can always be set to a completely different string object during execution of the program. This was stressed in the discussion of Program 15.4. So, for example, consider the following:

Click here to view code image

```
str1 = @"This is a string";
...
str1 = [str1 substringFromIndex: 5];
```

In this case, str1 is first set to a constant character string object. Later in the program, it is set to a substring. In such a case, str1 could be declared as either a mutable or an immutable string object. Be sure that you understand this point.

Program 15.6 shows some ways to work with mutable strings in your programs.

# Program 15.6

Click here to view code image

```
// Basic String Operations - Mutable Strings

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
 @autoreleasepool {
 NSString *str1 = @"This is string A";
 NSString *search, *replace;
 NSMutableString *mstr;
 NSRange substring;

 // Create mutable string from nonmutable

 mstr = [NSMutableString stringWithString: str1];
 NSLog (@"%@", mstr);
```