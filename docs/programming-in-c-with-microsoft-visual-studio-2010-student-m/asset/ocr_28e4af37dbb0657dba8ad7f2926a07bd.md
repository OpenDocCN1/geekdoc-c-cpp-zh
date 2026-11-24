# Obtaining Type Information at Run Time

> > When you develop an expression tree, you cannot use the properties of C# objects directly
> >
> > You must use reflection to access object types and members
> > - Use the Type class to represent the type of an object
> > - Use the MemberInfo class to represent a member
> >
> > Type stringType = typeof(string);
> > MemberInfo stringLength = stringType.GetProperty("Length");
> >
> > Represents the string type
> > Represents the Length member

# Key Points

The C# compiler enforces type safety and generates compiler errors if your code is not type safe. When you use expression trees, type safety is checked at run time after an expression has been constructed, but before it is evaluated. Some Expression methods, such as MakeMemberAccess, expect you to provide type information about the member that is referenced. Other methods, such as Expression.Constant and Expression.Parameter, expect you to provide information about the type of the constant or parameter that is involved in an expression. You can use reflection to obtain this type information dynamically.

# The System.Type Type

The simplest way to obtain information about a type is to use the typeof operator. This operator expects a type as its argument and returns a System.Type object that contains detailed metadata that describes this type. The common language runtime (CLR) can use this metadata to perform type checking.

Using reflection to obtain type information is a computationally expensive operation. If you only need to reference a type once, you can use the typeof