# # Using auto in Function Return Types

C++ is a type-safe language, providing an important assurance that all data will remain in the form it takes when its variable is declared. The burden has been on the programmer to use each variable according to type. But with each new version of the language, more type safety has been ensured by the compiler.

In C++11, the auto keyword could be used in a variable declaration to let the compiler infer the data type. This made it possible to do things like this:

```
auto length = 50;
auto width = 30;
auto height = 3;
auto area = length * width * height;

std::cout << "Area: " << area << std::endl;
```

The variables all are integers, which the compiler knows. The length, width, and height variables are integers because they are assigned integer literals as values when they are declared. The area variable is an integer because it is the result of an expression multiplying three integers.

C++ extends this type inference capability by making it possible to use auto as the return type of a function.

As the compiler does with variable declarations, the auto keyword causes the function’s return type to be determined by the context. This function has auto as the return type:

```
auto getSalaryMultiple(int years)
{
  if (years < 10)
  {
    return 1.1;
  }
  return 1.25;
}
```

The function takes the years an employee has worked as a parameter, returning a multiplier of 1.1 for less than 10 years and 1.25 otherwise. This would be multiplied by the employee’s current salary to calculate the new salary.

The compiler determines that the function returns a double value because both return statements return literals of that type.

In order for auto to be used as a function’s return type, every return statement in that function must return the same type. If the preceding code was changed so that the final statement returned 2 instead of 1.25, compilation fails with this error message:

```
error: inconsistent deduction for 'auto': 'double' and then 'int'
```