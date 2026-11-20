# Section 8.10 Garbage Collection

+   - The Java Virtual Machine (JVM) performs garbage collection (p. 403) to reclaim the memory occupied by objects that are no longer in use. When there are no more references to an object, the object is eligible for garbage collection the next time the JVM executes its garbage collector.

# Section 8.11 static Class Members

+   - A static variable (p. 409) represents classwide information that's shared among the class's objects.
+   - Static variables have class scope. A class's public static members can be accessed through a reference to any object of the class, or they can be accessed by qualifying the member name with the class name and a dot (.). Client code can access a class's public static members only through methods of the class.
+   - static class members exist as soon as the class is loaded into memory.
+   - A method declared static cannot directly access a class's instance variables and instance methods, because a static method can be called even when no objects of the class have been instantiated.
+   - The this reference cannot be used in a static method.

# Section 8.12 static Import

+   - A static import declaration (p. 407) enables you to refer to imported static members without the class name and a dot (.). A single static import declaration imports one static member, and a static import on demand imports all static members of a class.

# Section 8.13 final Instance Variables

+   - In the context of an app's code, the principle of least privilege states that code should be granted only the amount of privilege and access that it needs to accomplish its designated task.
+   - Keyword final specifies that a variable is not modifiable. Such variables must be initialized when they're declared or by each of a class's constructors.

# Section 8.14 Package Access

+   - If no access modifier is specified for a method or variable when it's declared in a class, the method or variable is considered to have package access (p. 409).
+   - Classes from the same package can access each other's package-access members directly through references to objects of the appropriate classes, or for static members through the class name.

# Section 8.15 Using BigDecimal for Precise Monetary Calculations

+   - Any application that requires precise floating-point calculations without rounding errors—such as those in financial applications—should use class BigDecimal (package java.math, p. 410).
+   - BigDecimal static method valueOf (p. 412) with a double argument returns a BigDecimal that represents the exact value specified.
+   - BigDecimal method add (p. 412) adds its argument BigDecimal to the BigDecimal on which the method is called and returns the result.
+   - BigDecimal provides the constants ONE (1), ZERO (0) and TEN (10).
+   - BigDecimal method pow (p. 412) raises its argument to the power in its second argument.
+   - BigDecimal method multiply (p. 412) multiplies its argument BigDecimal with the BigDecimal on which the method is called and returns the result.
+   - Class NumberFormatter (package java.text; p. 412) provides capabilities for formatting numeric values as locale-specific Strings. The class's static method getCurrencyInstance returns a pre-configured NumberFormat for local-specific currency values. NumberFormat method format performs the formatting.