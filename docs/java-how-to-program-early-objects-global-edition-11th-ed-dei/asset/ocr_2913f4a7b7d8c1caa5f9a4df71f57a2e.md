list of enum constants, each representing a unique value. The identifiers in an enum must be unique. Variables of an enum type can be assigned only constants of that enum type.

+   - Constants can also be declared as private static final variables. Such constants are declared by convention with all capital letters to make them stand out in the program.

# Section 6.11 Scope of Declarations

+   - Scope (p. 288) is the portion of the program in which an entity, such as a variable or a method, can be referred to by its name. Such an entity is said to be “in scope” for that portion of the program.

+   - The scope of a parameter declaration is the body of the method in which the declaration appears.

+   - The scope of a local-variable declaration is from the point at which the declaration appears to the end of that block.

+   - The scope of a local-variable declaration that appears in the initialization section of a for statement’s header is the body of the for statement and the other expressions in the header.

+   - The scope of a method or field of a class is the entire body of the class. This enables a class’s methods to use simple names to call the class’s other methods and to access the class’s fields.

+   - Any block may contain variable declarations. If a local variable or parameter in a method has the same name as a field, the field is shadowed (p. 288) until the block terminates execution.

# Section 6.12 Method Overloading

+   - Java allows overloaded methods (p. 290) in a class, as long as the methods have different sets of parameters (determined by the number, order and types of the parameters).

+   - Overloaded methods are distinguished by their signatures (p. 291)—combinations of the methods’ names and the number, types and order of their parameters, but not their return types.

# Self-Review Exercises

# 6.1 Fill in the blanks in each of the following statements:

+   a) A method is invoked with a(n) _______.

+   b) A variable known only within the method in which it’s declared is called a(n) _______.

+   c) The _______ statement in a called method can be used to pass the value of an expression back to the calling method.

+   d) The keyword _______ indicates that a method does not return a value.

+   e) Data can be added or removed only from the _______ of a stack.

+   f) Stacks can be known as _______ data structures; the last item pushed (inserted) onto the stack is the first item popped (removed) from the stack.

+   g) The three ways to return control from a called method to a caller are _______, _______ and _______.

+   h) An object of class _______ produces truly random numbers.

+   i) The method-call stack contains the memory for local variables on each invocation of a method during a program’s execution. This data, stored as a portion of the method-call stack, is known as the _______ or _______ of the method call.

+   j) If there are more method calls than can be stored on the method-call stack, an error known as a(n) _______ occurs.

+   k) The _______ of a declaration is the portion of a program that can refer to the entity in the declaration by name.

+   l) It’s possible to have several methods with the same name, each operating on different types or numbers of arguments. This feature is called method _______.

# 6.2 For the class Craps in Fig. 6.8, state the scope of each of the following entities:

+   a) the variable randomNumbers.