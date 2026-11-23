
## 15

## Overloading C++ Operators

### WHAT'S IN THIS CHAPTER?

- What operator overloading is
- Rationale for overloading operators
- Limitations, caveats, and choices in operator overloading
- Summary of operators you can, cannot, and should not overload
- How to overload unary plus, unary minus, increment, and decrement
- How to overload the I/O stream operators (operator<< and operator>>)
- How to overload the subscripting (array index) operator
- How to write multidimensional subscripting operators
- How to overload the function call operator
- How to overload the dereferencing operators (* and ->)
- How to write conversion operators
- How to overload the memory allocation and deallocation operators
- How to define your own user-defined literal operators
- The available standard literal operators

### WILEY.COM DOWNLOADS FOR THIS CHAPTER

Please note that all the code examples for this chapter are available as part of the chapter’s code download on this book’s website at www.wiley.com/go/proc++6e on the Download Code tab.

C++ allows you to redefine the meanings of operators, such as +, -, and =, for your classes.
Many object-oriented languages do not provide this capability, so you might be tempted to disregard
its usefulness in C++. However, it is instrumental for making your classes behave similarly to built-in
types such as ints and doubles. It is even possible to write classes that look like arrays, functions,
or pointers.

Chapter 5, "Designing with Classes," and Chapter 6, "Designing for Reuse," introduce object-oriented
design and operator overloading, respectively. Chapter 8, "Gaining Proficiency with Classes and
Objects," and Chapter 9, "Mastering Classes and Objects," present the syntax details for objects and
for basic operator overloading. This chapter picks up operator overloading where Chapter 9 left off.

## OVERVIEW OF OPERATOR OVERLOADING

As Chapter 1, "A Crash Course in C++ and the Standard Library," explains, operators in C++ are
symbols such as +, -, *, and <<. They work on built-in types such as int and double to allow you
to perform arithmetic, logical, and other operations. There are also operators such as -> and * that
allow you to dereference pointers. The concept of operators in C++ is broad, and even includes []
(array index), () (function call), casting, and the memory allocation and deallocation operators.
Operator overloading allows you to change the behavior of language operators for your classes.
However, this capability comes with rules, limitations, and choices.

### Why Overload Operators?

Before learning how to overload operators, you probably want to know why you would ever want to
do so. The reasons vary for the different operators, but the general guiding principle is to make your
classes behave like built-in types. The closer your classes are to built-in types, the easier they will be
for clients to use. For example, if you want to write a class to represent fractions, it's quite helpful to
have the ability to define what +, -, *, and / mean when applied to objects of that class.

Another reason to overload operators is to gain greater control over the behavior in your program.
For example, you can overload memory allocation and deallocation operators for your classes to
specify exactly how memory should be distributed and reclaimed for each new object.

It's important to emphasize that operator overloading doesn't necessarily make things easier for you
as the class designer; its main purpose is to make things easier for users of the class.

### Limitations to Operator Overloading

Here is a list of things you cannot do when you overload operators:

- You cannot add new operator symbols. You can only redefine the meanings of operators
already in the language. The table in the section "Summary of Overloadable Operators" later
in this chapter lists all of the operators that you can overload.

- There are a few operators that you cannot overload, such as . and .* (member access in an
object), :: (scope resolution operator), and ?: (the conditional operator). The table lists all
the operators that you *can* overload. The operators that you can't overload are usually not
those you would care to overload anyway, so you shouldn't find this restriction limiting.

- The arity describes the number of arguments, or operands, associated with the operator. You can change the arity only for the function call, new, and delete operators, and, since C++23, also for the subscripting operator (array index), []. For all other operators, you cannot change the arity. Unary operators, such as ++, work on only one operand. Binary operators, such as /, work on two operands.

- You cannot change the precedence nor the associativity of an operator. The precedence is used to decide which operators need to be executed before other operators, while the associativity can be either left-to-right or right-to-left and specifies in which order operators of the same precedence are executed. Again, this constraint shouldn't be cause for concern in most programs because there are rarely benefits to changing the order of evaluation, but, in certain domains, it's something to keep in mind. For example, if you are writing a class to represent mathematical vectors and would like to overload the ^ operator to be able to raise a vector to a certain power, then keep in mind that ^ has lower precedence compared to many other operators such as +. For instance, suppose x and y are mathematical vectors, writing x^3+y will be evaluated as x^(3+y) and not as (x^3)+y as you probably intended.

- You cannot redefine operators for built-in types. The operator must be a member function in a class, or at least one of the arguments to a global overloaded operator function must be a user-defined type (for example, a class). This means that you cannot do something ridiculous, such as redefine + for ints to mean subtraction (though you could do so for your own classes). The one exception to this rule is the memory allocation and deallocation operators; you can replace the global operators for all memory allocations in your program.

Some of the operators already mean two different things. For example, operator- can be used as a binary operator (as in x-y-z) or as a unary operator (as in x-y). The * operator can be used for multiplication or for dereferencing a pointer. The << operator is the stream insertion operator or the left-shift operator, depending on the context. For such dual-meaning operators, you can overload both meanings.

### Choices in Operator Overloading

When you overload an operator, you write a global function or member function with the name operatorx, where x is the symbol for some operator, and with optional whitespace between operator and x. For example, Chapter 9 declares operator+ for SpreadsheetCell objects like this:

```
SpreadsheetCell operator+(const SpreadsheetCell& lhs, const SpreadsheetCell& rhs);
```

The following sections describe some choices involved in each overloaded operator you write.

### Member Function or Global Function

First, you must decide whether your operator should be a member function of your class or a global function. The latter can be a friend of the class, although that should be a last resort — adding friends to a class should be limited as much as possible, as they can access private data members directly and thus circumvent the data-hiding principle.

How do you choose between a member function or a global function? First, you need to understand the difference between these two choices. When the operator is a member function of a class, the left-hand side of the operator expression must always be an object of that class. If you write a global function, the left-hand side can be an object of a different type.

There are three different types of operators:

- Operators that must be member functions. The C++ language requires some operators to be member functions of a class because they don't make sense outside of a class. For example, operator= is tied so closely to the class that it can't exist anywhere else. The table in the section “Summary of Overloadable Operators” lists those operators that must be member functions. Most operators do not impose this requirement.

- Operators that must be global functions. Whenever you need to allow the left-hand side of the operator to be a variable of a different type than your class, you must make the operator a global function. This rule applies specifically to the << and >> insertion and extraction streaming operators, where the left-hand side is an iostream object, not an object of your class. It also applies to commutative operators like binary + and -, which should allow variables that are not objects of your class on the left-hand side. A global function is required if implicit conversions are desired for the left operand of a binary operator. Chapter 9 discusses this problem.

- Operators that can be either member functions or global functions. There is some disagreement in the C++ community on whether it’s better to write member functions or global functions to overload operators. However, I recommend the following rule: make every operator a member function unless you must make it a global function, as described previously. One major advantage to this rule is that member functions can be virtual, while global functions obviously cannot. Therefore, when you plan to write overloaded operators in an inheritance tree, you should make them member functions if possible.

When you write an overloaded operator as a member function, you should mark it const if it doesn’t change the object. That way, it can be called on const objects.

When you write an overloaded operator as a global function, put it in the same namespace that contains the class for which the operator is written.

### Choosing Argument Types

You are somewhat limited in your choice of argument types because, as stated earlier, for most operators you cannot change the number of arguments. For example, operator/ must always have two arguments if it is a global function, and one argument if it’s a member function. The compiler issues an error if it differs from this standard. In this sense, the operator functions are different from normal functions, which you can overload with any number of parameters. Additionally, although you can write the operator for whichever types you want, the choice is usually constrained by the class for which you are writing the operator. For example, if you want to implement addition for class T, you don’t write an operator+ that takes two strings! The real choice arises when you try to determine whether to take parameters by value or by reference and whether to make them const.

The choice of value versus reference is easy: you should take every non-primitive parameter type by reference, unless the function always makes a copy of the passed object, see Chapter 9.
