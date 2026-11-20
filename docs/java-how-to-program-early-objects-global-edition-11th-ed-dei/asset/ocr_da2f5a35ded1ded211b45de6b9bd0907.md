# Section 17.11.1 Mapping String: to Uppercase

+   - Stream method map receives as an argument an object that implements the functional interface Function. This interface represents a one-parameter method that performs a task with its parameter then returns the result.
+   - An unbound instance-method reference has the form ClassName::instanceMethodName. The compiler converts this to a one-parameter lambda that invokes the instance method on the lambda’s parameter, which must have type ClassName.

# Section 17.11.2 Filtering Strings: Then Sorting Them in Case-Insensitive Ascending Order

+   - An overload of Stream method sorted receives a Comparator, which defines a compare method that returns a negative value if the first value being compared is less than the second, 0 if they’re equal and a positive value if the first value is greater than the second.
+   - By default, method sorted uses the natural order for the type. Passing the predefined Comparator String.CASE_INSENSITIVE_ORDER performs a case-insensitive sort.

# Section 17.11.3 Filtering Strings: Then Sorting Them in Case-Insensitive Descending Order

+   - Functional interface Comparator contains default method reversed, which reverses an existing Comparator’s ordering.

# Section 17.12.1 Creating and Displaying a List<Employee>

+   - Stream method forEach accepts as its argument an object that implements the Consumer functional interface, which represents an action to perform on each element of the stream—the corresponding method receives one argument and returns void.

# Section 17.12.2 Filtering Employees with Salaries in a Specified Range

+   - You can store a lambda in a variable for later use.
+   - The Comparator interface’s static method comparing receives a Function that performs a task on its argument and returns the result. The Comparator returned by method comparing calls its Function argument on each of two stream elements, then returns a negative value if the first is less than the second, 0 if they’re equal and a positive value if the first is greater than the second.
+   - One of the nice performance features of lazy evaluation is the ability to short-circuit evaluation to stop processing the stream pipeline as soon as the desired result is available.
+   - Stream method findFirst—a short-circuiting terminal operation—processes the stream pipeline and terminates processing as soon as the first object from the stream’s intermediate operation(s) is found.
+   - Method findFirst then returns an Optional containing the object that was found, if any. optional method get returns the matching object; otherwise, it throws a NoSuchElementException.

# Section 17.12.3 Sorting Employees By Multiple Fields

+   - Comparators may be composed via default method thenComparing.
+   - Many functional interfaces in the package java.util.function package provide default methods that enable you to compose functionality.
+   - Interface IntPredicate’s default method and performs a logical AND with short-circuit evaluation between the IntPredicate on which it’s called and the one it receives as an argument.
+   - Interface IntPredicate’s default method negate reverses the boolean value of the IntPredicate on which it’s called.