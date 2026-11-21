later in the book that it's more efficient to do it with member initializers, and some types of data members must be initialized this way.

+   - The UML models constructors as operations in a class diagram's third compartment with the word “constructor” between guillemets (« and ») before the constructor's name.

# Section 3.6 Placing a Class in a Separate File for Reusability

+   - Class definitions, when packaged properly, can be reused by programmers worldwide.

+   - It's customary to define a class in a header (p. 83) that has a .h filename extension.

# Section 3.7 Separating Interface from Implementation

+   - If the class's implementation changes, the class's clients should not be required to change.

+   - Interfaces define and standardize the ways in which things such as people and systems interact.

+   - A class's public interface (p. 87) describes the public member functions that are made available to the class's clients. The interface describes what services (p. 87) clients can use and how to request those services, but does not specify how the class carries out the services.

+   - Separating interface from implementation (p. 87) makes programs easier to modify. Changes in the class's implementation do not affect the client as long as the class's interface remains unchanged.

+   - You should never place using directives and using declarations in headers.

+   - A function prototype (p. 87) contains a function's name, its return type and the number, types and order of the parameters the function expects to receive.

+   - Once a class is defined and its member functions are declared (via function prototypes), the member functions should be defined in a separate source-code file.

+   - For each member function defined outside of its corresponding class definition, the function name must be preceded by the class name and the scope resolution operator (:: p. 89).

# Section 3.8 Validating Data with set Functions

+   - Class string's size member function (p. 93) returns the number of characters in a string.

+   - Class string's member function substr (p. 95) returns a new string containing a copy of part of an existing string. The first argument specifies the starting position in the original string. The second specifies the number of characters to copy.

# Self-Review Exercises

# 3.1

Fill in the blanks in each of the following:

+   a) Every class definition contains the keyword ______ followed immediately by the class's name.

+   b) A class definition is typically stored in a file with the ______ filename extension.

+   c) Each parameter in a function header specifies both a(n) ______ and a(n) ______.

+   d) When each object of a class maintains its own version of an attribute, the variable that represents the attribute is also known as a(n) ______.

+   e) Keyword public is a(n) ______.

+   f) Return type ______ indicates that a function will perform a task but will not return any information when it completes its task.

+   g) Function ______ from the <string> library reads characters until a newline character is encountered, then copies those characters into the specified string.

+   h) When a member function is defined outside the class definition, the function header must include the class name and the ______, followed by the function name to “tie” the member function to the class definition.