```
Car c;
c.speed(c);
```

In the preceding code snippet, the c instance of the Car class invokes the speed() method and c is information passed as an argument.

The members of a class, such as method and fields and even the class itself can have a level of protection, so that they cannot be misused. Let's discuss the how the class members and the class can be protected in the following section.

# 1.2 Explaining Access Specifiers

The members of a class have its visibility in the same class or other classes in order to protect them from unauthorized access. Even the classes have their associated accessibility. How and where a member of a class is accessed is determined by access specifiers. In Java programming language, public, protected, private, and default are the available access specifiers. The access specifiers available in Java are described as follows:

+   - public: Allows the class members to be accessed from anywhere in the program. You can access public classes, methods, and fields from everywhere. The public classes, methods, or fields are used only if you explicitly want to offer access to these members and if this access cannot do any harm.
+   - protected: Allows the class members to be accessed from within the same class to which they belong, within its subclasses, and within classes in the same package, but not from other packages. The protected access specifier cannot be used with class declaration.
+   - private: Makes the class members to be accessed from within the same class to which they belong. When you declare a method or field as private, it is not visible within subclasses and is not inherited by subclasses. The private access specifier works opposite to the public access specifier. The concept of encapsulation, in which, data are hidden within the class and accessor methods are provided, is implemented through the use of private access specifier.
+   - default: Represents an access specifier that is enforced by the Java compiler when you do not specify any access specifier while declaring class, method, or field. The class, method or field with the default access specifier can be accessed from within the same package to which the class, method or field belongs. These are not accessible outside the package they belong to.

Let's move on and discuss how private, protected, and public members of a superclass are inherited in a subclass and how the accessibility of a superclass member is controlled using the access specifier.

# Using the public Access Modifier

The public access modifier is the least restrictive of all the access modifiers. In other words, a public variable can be accessed within the class in which it is declared or within its subclass. In addition, a public variable is also accessible from any class inside and outside the package it is declared. If the members of a superclass are public, then they can be accessed from a subclass either inside or outside a package without any difficulty.