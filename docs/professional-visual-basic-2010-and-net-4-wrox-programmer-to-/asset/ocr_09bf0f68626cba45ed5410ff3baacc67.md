with a new method that has the same method signature. As you just saw, you can even combine these concepts not only to replace the implementation of a method from the base class, but also to simultaneously overload that method with other implementations that have different method signatures.

However, anytime you override a method using the Overrides keyword, you are subject to the rules governing virtual methods — meaning that the base class must give you permission to override the method. If the base class does not use the Overridable keyword, then you can’t override the method. Sometimes, however, you may need to override a method that is not marked as Overridable, and shadowing enables you to do just that.

The Shadows keyword can also be used to entirely change the nature of a method or other interface element from the base class, although that is something which should be done with great care, as it can seriously reduce the maintainability of your code. Normally, when you create an Employee object, you expect that it can act not only as an Employee, but also as a Person because Employee is a subclass of person. However, with the Shadows keyword, you can radically alter the behavior of an Employee class so that it does not act like a Person. This sort of radical deviation from what is normally expected invites bugs and makes code hard to understand and maintain.

Shadowing methods is very dangerous and should be used as a last resort. It is primarily useful in cases for which you have a preexisting component, such as a Windows Forms control that was not designed for inheritance. If you absolutely must inherit from such a component, you may need to use shadowing to “override” methods or properties. Despite the serious limits and dangers, it may be your only option. You will explore this in more detail later. First, let’s see how Shadows can be used to override nonvirtual methods.

# Overriding Nonvirtual Methods

Earlier in the chapter, you learned about virtual methods and how they are automatically created in Visual Basic when the Overrides keyword is employed. You can also implement nonvirtual methods in Visual Basic. Nonvirtual methods are methods that cannot be overridden and replaced by subclasses, so most methods you implement are nonvirtual.

> If you do not use the Overridable keyword when declaring a method, then it is nonvirtual.

In the typical case, nonvirtual methods are easy to understand. They can’t be overridden and replaced, so you know that there’s only one method by that name, with that method signature. Therefore, when you invoke it, there is no ambiguity about which specific implementation will be called. The reverse is true with virtual methods, where there may be more than one method of the same name, and with the same method signature, so you should understand the rules governing which implementation will be invoked.

Of course, you knew it couldn’t be that simple, and it turns out that you can override nonvirtual methods by using the Shadows keyword. In fact, you can use the Shadows keyword to override methods regardless of whether or not they have the Overridable keyword in the declaration.

> The Shadows keyword enables you to replace methods on the base class that the base-class designer didn't intend to be replaced.

Obviously, this can be very dangerous. The designer of a base class must be careful when marking a method as Overridable, ensuring that the base class continues to operate properly even when that method is replaced by another code in a subclass. Designers of base classes typically just assume that if they do not mark a method as Overridable, it will be called and not overridden. Thus, overriding a nonvirtual method by using the Shadows keyword can have unexpected and potentially dangerous side effects, as you are doing something that the base-class designer assumed would never happen.

If that isn’t enough complexity, it turns out that shadowed methods follow different rules than virtual methods when they are invoked. That is, they do not act like regular overridden methods; instead, they follow a