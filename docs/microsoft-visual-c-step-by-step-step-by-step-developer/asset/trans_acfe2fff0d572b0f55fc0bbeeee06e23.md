

| Join data held in two different collections | Use the Join method, specifying the collection with which to join, the join criteria, and the fields for the result. For example:<br>var citiesAndCustomers = customers<br>    .Join(<br>        custs => custs.CompanyName,<br>        addrs => addrs.CompanyName,<br>        (custs, addrs) => new { custs.FirstName,<br>            custs.LastName, addrs.Country });<br>Or, use the join query operator. For example:<br>var countriesAndCustomers =<br>    from c in customers<br>    join a in addresses<br>    on c.CompanyName equals a.CompanyName<br>    select new { c.FirstName, c.LastName, a.Country<br>    }; |
| Force immediate generation of the results for a LINQ query | Use the ToList or ToArray method to generate a list or an array containing the results. For example:<br>var allEmployees =<br>    from e in empTree.ToList<Employee>()<br>    select e; |

## Operator overloading

After completing this chapter, you will be able to:

- Explain how operator overloading works.
- Write increment and decrement operators for your own types.
- Understand the nuances of operators in structs and classes.
- Explain the need to implement some operators as pairs.
- Override operators in a struct, and implement custom equality operators.
- Implement implicit and explicit conversion operators for your own types.

The examples throughout this book make great use of the standard operator symbols (such as + and -) to perform standard operations (such as addition and subtraction) on types (such as int and double). Many of the built-in types come with their own predefined behaviors for each operator. You can also define how operators should behave in your own structures and classes, which is the subject of this chapter.

### Understanding operators

It's worth recapping some of the fundamental aspects of operators before delving into the details of how they work and how you can overload them. The following list summarizes these aspects:

- You use operators to combine operands into expressions. Each operator has its own semantics, which are dependent on the type it works with. For example, the addition (+) operator means add when you use it with numeric types or concatenate when you use it with strings.
- Each operator has a precedence. For example, the multiplication (*) operator has a higher precedence than the + operator. This means that the expression a + b * c is the same as a + (b * c).
- Each operator has an *associativity* that defines whether it evaluates from left to right or from right to left. For example, the equals (=) operator is right-associative (it evaluates from right to left), so `a = b = c` is the same as `a = (b = c)`.
- A *unary operator* is an operator that has just one operand. For example, the increment operator (++) is a unary operator.
- A *binary operator* is an operator that has two operands. For example, the * operator is a binary operator.

### Operator constraints

This book presents many examples of how you can overload methods when defining your own types. With C#, you can also overload many of the existing operator symbols for your own types, although the syntax is slightly different. When you do this, the operators you implement automatically fall into a well-defined framework with the following rules:

- You can't change the precedence or associativity of an operator. Precedence and associativity are based on the operator symbol (for example, +) and not on the type (for example, int) on which the operator symbol is being used. So, the expression `a + b * c` is always the same as `a + (b * c)` regardless of the types of a, b, and c.
- You can't change the multiplicity (the number of operands) of an operator. For example, * (the symbol for multiplication) is a binary operator. If you declare a * operator for your own type, it must be a binary operator.
- You can't invent new operator symbols. For example, you can't create an operator symbol such as ** for raising one number to the power of another number. You'd have to define a method to do that.
- You can't change the meaning of operators when they are applied to built-in types. For example, the expression `1 + 2` has a predefined meaning, and you're not allowed to override this meaning. If you could do this, things would be too complicated.
- You can't overload some operator symbols. For example, you can't overload the dot (.) operator, which indicates access to a class member. Again, if you could do this, it would lead to unnecessary complexity.

> Tip: You can use indexers to simulate [ ] as an operator. Similarly, you can use properties to simulate assignment (=) as an operator, and you can use delegates to mimic a function call as an operator.

### Overloaded operators

To define your own operator behavior, you must overload a selected operator. You use method-like syntax with return type and parameters, but the name of the method is the keyword operator together with the operator symbol that you’re declaring. For example, the following code shows a user-defined structure named Hour that defines a binary + operator to add together two instances of Hour.

```
struct Hour
{
    public Hour(int initialValue) => this.value = initialValue;

    public static Hour operator +(Hour lhs, Hour rhs) => new Hour(lhs.value + rhs.value);
    ...
    private int value;
}
```

Notice the following:

- The operator is public. All operators *must* be public.
- The operator is static. All operators *must* be static. Operators are never polymorphic and cannot use the `virtual`, `abstract`, `override`, or `sealed` modifiers.
- A binary operator (such as the + operator shown in this example) has two explicit arguments, and a unary operator has one explicit argument. (C++ programmers should note that operators never have a hidden `this` parameter.)

> **Tip** When you declare highly stylized functionality (such as operators), it’s useful to adopt a naming convention for the parameters. For example, developers often use `lhs` and `rhs` (acronyms for left-hand side and right-hand side, respectively) for binary operators.

When you use the + operator on two expressions of type Hour, the C# compiler automatically converts your code to a call to your operator + method. The C# compiler transforms this code

```
Hour Example(Hour a, Hour b) => a + b;
```

to this:

```
Hour Example(Hour a, Hour b) => Hour.operator +(a, b); // pseudocode
```

Note, however, that this syntax is pseudocode and not valid C#. You can use a binary operator only in its standard infix notation (with the symbol between the operands).

There is one final rule that you must follow when declaring an operator: At least one parameter must be of the containing type. In the preceding + example for the Hour class, one of the parameters, a or b, must be an Hour object. In this example, both parameters are Hour objects. However, suppose, for example, that you want to define additional implementations of operator + that add an integer (a number of hours) to an Hour object. In that case, the first parameter could be Hour, and the second parameter could be the integer. This rule makes it easier for the compiler to know where to look when trying to resolve an operator invocation, and it also ensures that you can't change the meaning of the built-in operators.

### Creating symmetric operators

In the preceding section, you saw how to declare a binary + operator to add together two instances of type Hour. The Hour structure also has a constructor that creates an Hour from an int. This means that you can add together an Hour and an int; you just have to first use the Hour constructor to convert the int to an Hour, as in the following example:

```
Hour a = ...;
int b = ...;
Hour later = a + new Hour(b);
```

This is certainly valid code, but it isn't as clear and concise as adding an Hour and an int directly, like this:

```
Hour a = ...;
int b = ...;
Hour later = a + b;
```

To make the expression a + b valid, you must specify what it means to add together an Hour (a, on the left) and an int (b, on the right). In other words, you must declare a binary + operator whose first parameter is an Hour and whose second parameter is an int. The following code shows the recommended approach:

```
struct Hour
{
    public Hour(int initialValue) => this.value = initialValue;
    ...
    public static Hour operator +(Hour lhs, Hour rhs) => new Hour(lhs.value + rhs.value);
    public static Hour operator +(Hour lhs, int rhs) => lhs + new Hour(rhs);
    ...
    private int value;
}
```

Notice that all the second version of the operator does is construct an Hour from its int argument and then call the first version. In this way, the real logic behind the operator is held in a single place. The point is that the extra operator + simply makes existing functionality easier to use. Also, notice that you should not provide many different versions of this operator, each with a different second parameter type; instead, cater to the common and meaningful cases only, and let the user of the class take any additional steps if an unusual case is required.

This operator + declares how to add together an Hour as the left operand and an int as the right operand. It does not declare how to add together an int as the left operand and an Hour as the right operand:

```
int a = ...;
Hour b = ...;
Hour later = a + b; // compile-time error
```

