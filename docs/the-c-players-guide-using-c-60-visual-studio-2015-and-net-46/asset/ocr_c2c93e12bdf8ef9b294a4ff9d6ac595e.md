# # Glossary

**.NET Framework**
The framework that C# is built for and utilizes, consisting of a virtual machine called the Common Language Runtime and a massive library of reusable code called the Framework Class Library. (Chapters 1 and 40.)

**.Abstract Class**
A class that you cannot create instances of. Instead, you can only create instances of derived classes. The abstract class is allowed to define any number of members, both concrete (implemented) and abstract (unimplemented). Derived classes must provide an implementation for any abstract members defined by the abstract base class before you can create instances of the type. (Chapter 22.)

**.Abstract Method**
A method declaration that does not provide an implementation or body. Abstract methods can only be defined in abstract classes. Derived classes that are not abstract must provide an implementation of the method. (Chapter 22.)

**.Accessibility Level**
Types and members are given different levels that they can be accessed from, ranging from being available to anyone who has access to the code, down to only being accessible from within the type they are defined in. More restrictive accessibility levels make something less vulnerable to tampering, while less restrictive levels allow more people to utilize the code to get things done. It is important to point out that this is a mechanism provided by the C# language and the .NET Framework to make programmer's

lives easier, but it is not a way to prevent hacking, as there are still ways to get access to the code. Types and type members can be given an access modifier, which specifies what accessibility level it has. The private accessibility level is the most restrictive, and means the code can only be used within the type defining it. protected can be used when defining the type and it and any derived types. internal indicates that any code within the same assembly—that is, anyone that defines it, and public indicates it can be used by anyone who has access to the code. Additionally, the combination of protected internal can be used to indicate that it can be used within the defining type, a derived type, or within the same assembly. (Chapters 18 and 21.)

**.Accessibility Modifier**
See Accessibility Level.

**.Anonymous Method**
A special type of method where no name is ever supplied for it. Instead, a delegate is used, and the method body is supplied inline. Because of their nature, anonymous methods cannot be reused in multiple locations. Lambda expressions largely supersede anonymous methods and should usually be used instead. (Chapter 35.)

**.Argument**
See parameter.

**.Array**
A collection of multiple values of the same type, placed together in a list-like structure. (Chapter 13.)