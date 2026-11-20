# Summary

# Section 3.2 Instance Variables, set Methods and get Methods

+   - Each class you create becomes a new type that can be used to declare variables and create objects.
+   - You can declare new classes as needed; this is one reason Java is known as an extensible language.

# Section 3.2.1 Account Class with an Instance Variable, a set Method and a get Method

+   - Each class declaration that begins with the access modifier (p. 122) public must be stored in a file that has the same name as the class and ends with the .java filename extension.
+   - Every class declaration contains keyword class followed immediately by the class’s name.
+   - Class, method and variable names are identifiers. By convention all use camel-case names. Class names begin with an uppercase letter, and method and variable names begin with a lowercase letter.
+   - An object has attributes that are implemented as instance variables (p. 123) and carried with it throughout its lifetime.
+   - Instance variables exist before methods are called on an object, while the methods are executing and after the methods complete execution.
+   - A class normally contains one or more methods that manipulate the instance variables that belong to particular objects of the class.
+   - Instance variables are declared inside a class declaration but outside the bodies of the class’s method declarations.
+   - Each object (instance) of the class has its own copy of each of the class’s instance variables.
+   - Most instance-variable declarations are preceded with the keyword private (p. 123), which is an access modifier. Variables or methods declared with access modifier private are accessible only to methods of the class in which they’re declared.
+   - Parameters are declared in a comma-separated parameter list (p. 124), which is located inside the parentheses that follow the method name in the method declaration. Multiple parameters are separated by commas. Each parameter must specify a type followed by a variable name.
+   - Variables declared in the body of a particular method are local variables and can be used only in that method. When a method terminates, the values of its local variables are lost. A method’s parameters are local variables of the method.
+   - Every method’s body is delimited by left and right braces ({ and }).
+   - Each method’s body contains one or more statements that perform the method’s task(s).
+   - The method’s return type specifies the type of data returned to a method’s caller. Keyword void indicates that a method will perform a task but will not return any information.
+   - Empty parentheses following a method name indicate that the method does not require any parameters to perform its task.
+   - When a method that specifies a return type (p. 124) other than void is called and completes its task, the method must return a result to its calling method.
+   - The return statement (p. 125) passes a value from a called method back to its caller.
+   - Classes often provide public methods to allow the class’s clients to set or get private instance variables.

# Section 3.2.2 AccountTest Class That Creates and Uses an Object of Class Account

+   - A class that creates an object of another class, then calls the object’s methods, is a driver class.
+   - Scanner method nextLine (p. 126) reads characters until a newline character is encountered, then returns the characters as a String.