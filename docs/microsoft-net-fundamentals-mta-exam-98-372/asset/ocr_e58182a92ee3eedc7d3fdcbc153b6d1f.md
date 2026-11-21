In the previous code samples, you were able to instantiate a generic type with any type argument that you like. In some cases, you might want to have a control over the type arguments that may be used to instantiate a generic class. Say that you only support operations with the `string` data type or with an `Employee` class that you have defined elsewhere. You can put these restrictions in place by using constraints. Once you have put constraints in place, if the client code attempts to instantiate a class with a type that is not allowed by the constraint, the result is a compile-time error.

Constraints are specified using the where keyword. For example, consider the following class definition:

```
public class EmployeeRecord<T> where T : Employee
{
    public T employee;
}
```

This declaration ensures that when an instance of `EmployeeRecord` is created, the only valid type declarations are of the type `Employee` or one of classes derived from the `Employee` class. Once the compiler has this guarantee, it can allow methods and properties specific to the `Employee` class to be used in the `EmployeeRecord` class.

```
// Valid – type arguments satisfy the constraints
EmployeeRecord <Employee> employeeData =
    new EmployeeRecord<Employee>();
```

```
// Invalid – generates compile-time error
EmployeeRecord <string> employeeData =
    new EmployeeRecord <string>();
```

Constraints are used to make the generic code more reliable and less error-prone by specifying the types that will be supported.

When the code is compiled, the .NET Framework language compiler, such as the C# compiler, checks the code for verifiability. Verifiability is the process of making sure that the program is memory safe. *Memory safety* means that the program is only writing to or reading from the memory location it is intended to. For example, if a memory location stores a string value but the program tries to read that as an `Employee` value, unintended results could take place. By verifying that the program is memory safe, the compiler can help in eliminating such errors. In context of generics, verifiability can be checked by making sure that the constraints are checked each time when a class instance is created, a field is accessed, a method is invoked, and so on.

# Understanding Contravariant and Covariance

> Covariance is the ability to convert from less derived types to more derived types.
> Contravariance, on the other hand, is the ability to convert from more derived types to less derived types.

Covariance and contravariance of generic type parameters enable you to create instances of generic types whose type arguments are more derived (covariance) or less derived (contravariance) than what was specified in the definition of the generic type.

Covariance and contravariance are collectively referred to as variance. In contrast, a generic type parameter that is not marked covariant or contravariant is referred to as invariant. In the .NET Framework version 4, variant type parameters are restricted to generic interface and generic delegate types.