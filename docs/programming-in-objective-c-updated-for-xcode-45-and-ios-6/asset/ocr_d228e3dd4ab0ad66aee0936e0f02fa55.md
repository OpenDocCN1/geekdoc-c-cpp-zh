# Appendix B Objective-C 2.0 Language Summary

another of the three listed directives is used. For example, the following begins an interface declaration for a class called Point containing four instance variables:

```
@interface Point: NSObject
{
    @private
        int internalID;
    @protected
        float x;
        float y;
    @public
        BOOL valid;
}
```

The internalID variable is private, the x and y variables are protected (the default), and the valid variable is public.

These directives are summarized in Table B.6.

| If variable is declared after this directive... | ...then it can be referenced... | Comments |
|---|---|---|
| @protected | By instance methods in the class, instance methods in subclasses, and instance methods in category extensions to the class | This is the default. |
| @private | By instance methods in the class and instance methods in any category extensions to the class, but not by any subclasses | This restricts access to the class itself. |
| @public | By instance methods in the class, instance methods in subclasses, and instance methods in category extensions to the class; it can also be accessed from other functions or methods by applying the structure pointer indirection operator ( -> ) to an instance of the class followed by the name of the instance variable (as in myRect->numerators) | This should not be used unless necessary; it defeats the notion of data encapsulation. |