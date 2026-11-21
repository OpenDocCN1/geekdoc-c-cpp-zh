# How to work with sealed classes

In contrast to an abstract class that must be inherited, a sealed class is a class that can't be inherited. Because C# doesn't have to generate code that provides for inheritance and polymorphism when it compiles sealed classes, using them can result in a minor performance benefit. If you know that a class won't be used as a base class, then, you should consider creating a sealed class.

Figure 14-18 shows how to create and work with sealed classes, as well as sealed properties and methods. To create a sealed class, you include the sealed keyword in the class declaration as shown in the example at the top of this figure. Then, you add the members that are required by the class just as you do for any other class.

You can also seal selected properties and methods of a class by omitting the sealed keyword from the class declaration and coding it on just the properties and methods you want to seal. Then, you can use the class as a base class for other classes, but you can't override the sealed members. This is illustrated by the example in this figure.

This example uses three classes named A, B, and C. Class A is a base class that declares a virtual method named ShowMessage. Class B inherits class A and overrides the ShowMessage method. In addition, class B seals this method. Then, class C inherits class B and attempts to override the ShowMessage method. Because class B sealed the ShowMessage method, however, this results in a compiler error.

In most cases, an entire class will be sealed rather than specific methods or properties. Because of that, you won't have to worry about whether individual properties and methods of a class are sealed. If you ever encounter sealed properties or methods, however, you should now understand how they work.

Keep in mind too that it's often hard to know when someone else might want to inherit a class that you create. So you shouldn't seal a class unless you're certain that no one else will benefit by extending it.