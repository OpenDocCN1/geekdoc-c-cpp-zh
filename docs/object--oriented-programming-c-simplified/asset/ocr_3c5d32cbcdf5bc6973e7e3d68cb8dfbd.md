5. Binary operators overloaded through member function of the class take one argument and overloaded through friend function take two arguments.

6. Unary operators overloaded through member function of the class does not take any argument and overloaded through friend function must take one argument.

7. There are certain operators which cannot be overloaded. They are:

| S.No. | Operators | Name of Operator |
|---|---|---|
| 1. | :: | Scope resolution operator |
| 2. | . | Dot membership operator |
| 3. | .* | Pointer to member operator |
| 4. | ? : | Conditional operator |
| 5. | sizeof | The size of operator |

8. There are operators which cannot be overloaded using friend function. They are given as :

| S.No. | Operators | Name of Operator |
|---|---|---|
| 1. | = | Assignment operator |
| 2. | -> | Pointer to member operator |
| 3. | [ ] | Subscript operator |
| 4. | ( ) | Function call operator. |

# 8.7 TYPE CONVERSION

Many times in programming situations data types we like to convert one data type into another. Converting data types of a variable into other data type is known as type conversion. We have studied it earlier when we convert int to float, char to int, double to int etc. Compiler also does implicit type conversion. But all we studied involved all built-in types. In this section, we study type conversion with respect to user data type viz. class. We divide the study of type conversion into three parts.

+   1. Conversion from Built-in types to class type.
+   2. Conversion from class type to built-in types.
+   3. Conversion from one class type to another.

# 1. Conversion from Built-in Types to Class Type

When we want to convert basic built-in types into class types, the simple methods is to define parameterized constructor that takes an argument of basic type which you want to convert to class type. For example, when you want an int to be converted to class type say demo, define a one argument constructor type int in demo class as :