# Section 13.9.1 Null-Conditional Operator (?.)

+   C# 6's new null-conditional operator (?) accesses a property or calls a method only if its left operand is not null; otherwise, evaluation of the expression terminates and the value of the entire expression is null.

# Section 13.9.3 Nullable Types

+   - A nullable type is a value type that also can be null.
+   - You specify a nullable type by following a value type's name with a question mark (?).
+   - The GetValueOrDefault method checks whether a nullable-type variable contains a value. If so, the method returns that value; otherwise, it returns the value type's default value.
+   - The hasValue property returns true if a nullable-type variable contains a value; otherwise, it returns false.
+   - The Value property returns the nullable-type variable's underlying value.

# Section 13.9.4 Null Coalescing Operator (??)

+   The null coalescing operator (??) has two operands. If the left operand is not null, the entire expression evaluates to the left operand's value; otherwise, it evaluates to the right operand's value.

# Section 13.10 Exception Filters and the C# 6 when Clause

+   - Prior to C# 6, you could catch an exception based only on its type.
+   - C# 6 introduces exception filters that enable you to catch an exception based on a catch's exception type and a condition that's specified with a when clause.
+   - You also can specify an exception filter for a general catch clause that does not provide an exception type.
+   - A catch class with an exception filter catches an exception only if the when clause's condition is true.
+   - If an exception filter's condition is false, the exception will not be caught and the original exception's stack-trace information will be preserved until the exception is caught.

# Terminology

+   catch an exception
+   catch block
+   divide by zero
+   DivideByZeroException class
+   error-processing code
+   exception
+   Exception Assistant
+   Exception class
+   exception filter
+   exception handling
+   exception-handling program
+   finally block
+   FormalException class
+   general catch clause
+   GetValueOrDefault method of a nullable type
+   handle an exception
+   HasValue property of a nullable type
+   HelpLink property of class Exception
+   IndexOutOfRangeException class
+   InnerException property of class Exception
+   memory leak
+   method-call stack
+   null coalescing operator (??)
+   null conditional operator (?)
+   nullable type
+   NullReferenceException class
+   out-of-range array index
+   resource leak
+   resumption model of exception handling
+   rethrow an exception
+   robust program
+   Source property of class Exception