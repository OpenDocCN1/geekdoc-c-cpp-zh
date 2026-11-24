
## 16.3 Operator Overloading

In Chapter 14, we created a sorted linked list that contained items of class Entry. To accomplish this task, we had to rewrite the list algorithms using function ComparedTo rather than the relational operators. We can avoid that step by using another advanced feature of C++: operator overloading.

Here is the Date class from the last chapter enhanced with functions that overload the relational operators <, >, and ==. The function prototypes are shaded.

```
class Date
{
public:
   Date();
   Date(int initMonth, int initDay, int initYear);
   // Knowledge responsibilities
   int GetMonth() const;
   int GetDay() const;
   int GetYear() const;

   bool operator<(const Date& otherDate) const;
   bool operator>(const Date& otherDate) const;
   bool operator==(const Date& otherDate) const;

private:
   int month;
   int day;
   int year;
};
```

The syntax for overloading a symbol is the word operator followed by the symbol to be overloaded. When we use these operators, they each have two operands, yet only one parameter is shown in the parameter list. Where is the other operand? The first operand is the object to which the operator is applied and the second operand is the parameter. Such functions are known in C++ as operator functions. Here are their implementations:

```
bool Date::operator<(const Date& otherDate) const
{
   if (year < otherDate.year)
      return true;
   else if (year > otherDate.year)
      return false;
   else if (month < otherDate.month)
      return true;
   else if (month > otherDate.month)
      return false;
   else if (day < otherDate.day)
      return true;
   else return false;
}
```

```
//**********************************************
bool Date::operator>(const Date& otherDate) const
{
    if (year > otherDate.year)
        return true;
    else if (year < otherDate.year)
        return false;
    else if (month > otherDate.month)
        return true;
    else if (month < otherDate.month)
        return false;
    else if (day > otherDate.day)
        return true;
    else return false;
}
```

```
//**********************************************
bool Date::operator==(const Date& otherDate) const
{
    return (month==otherDate.month) && (day==otherDate.day)
        && (year==otherDate.year);
}
```

Here is a test driver to show how we use these functions. In the exercises, you are asked to build a test plan for class Date and to overload the remaining relational operators.

![](img/072322c3be4443731901ac3fb2a79d1a_873_0.png)

```
date1 is greater than date2
date2 is less than date1
date1 is equal to date1
```

As you can see, objects of class Date can now be compared using the relational operators <, >, and ==. In these examples, the operand to the left of the operator is passed as the argument to the first operand in the function; that is, it is the object to which the function is applied. The operand to the right of the operator is passed as the argument to the parameter in the function's parameter list.

Here are some guidelines for overloading operators:

- 1. All C++ operators may be overloaded except ::, ,, sizeof, and ?.:

- 2. One operand of the overloaded operator must be a class instance.

- 3. You cannot change the standard order of operator precedence, define new operator symbols, change the number of operands of an operator, or change an operator's associativity.

- 4. Overloading unary operators: If data is of type SomeClass, and you want to overload, say, the unary minus operator, then you would write the operator function heading as data.operator-(). The empty parameter list tells the compiler that you mean the unary version of the minus operator. When you invoke the overloaded unary minus, the operand to the right of the operator is the object to which the function is applied.

2. For the increment and decrement operators, this syntax overloads their prefix (e.g., ++x) forms. Early C++ compilers did not allow overloading of the postfix (i.e., x++) forms of + and -. Newer compilers, however, support a heading of the form date::operator++(int dummy). Nothing is actually passed to the parameter dummy, and it automatically has the value 0. The name of the parameter doesn't have to be dummy; any identifier will work. The presence of this unused int parameter is just a syntactic trick to signal to the compiler that the function should be applied to the object to the left of the operator.

- 5. Overloading binary operators: If data is of type SomeClass and you have overloaded, say, the addition operator (+) in class SomeClass, then data + otherData is equivalent to data.operator+(otherData).

As we noted in Guideline 1, all but a few of the C++ operators can be overloaded, including assignment, array indexing, function calls, pointer dereferencing, and the stream (shift) operators. You should consult a C++ reference before attempting to overload (), [], ->, <<, and >>, as some additional considerations arise with these operators that we do not cover here.

## Using *this

In the preceding example, the > function is basically identical to the < function except that we used the > relational operator in all of the if statements. Once << has been defined for Date, it would be nice if we could avoid checking every member of a Date, and just write the body of the > function as follows:

```
return otherDate < thisDate; // Would be nice, but doesn't work
```

The problem with this statement is that thisDate isn't defined anywhere. How can we refer to a whole object from within itself? C++ solves this problem by providing a reserved word, this, that represents a pointer to the current object. To access the object, we have to dereference this with the * operator. The > function can then be rewritten as follows:

```
bool Date::operator>(const Date& otherDate) const
{
   return otherDate < *this; // Compares parameter with current object
}
```

Operator overloading is a very powerful feature of C++ that can make a user-defined type look nearly identical to a built-in type in terms of how it can be used in expressions and I/O. Some debate has arisen within the programming languages community about the desirability of operator overloading (the designers of Java, for example, deliberately omitted the capability from that language). Within a particular context, such as creating a matrix algebra package for scientific computing, the effect can enable programmers to express algorithms in very natural and compact syntax. However, heavy use of operator overloading can also lead to confusing code where it appears that expressions are manipulating built-in types when they are actually operating on user-defined types. For this reason, careful documentation and use of explanatory comments is an important adjunct to operator overloading.

- 16.3.1 Write a function heading for an operator function that overloads the less than operator (<). (pp. 845–847)
- 16.3.2 What is a benefit of using operator overloading? (p. 848)
- 16.3.3 What is a drawback of using operator overloading? (p. 848)

## 16.4 Exceptions

Suppose we're writing a program in which we frequently need to divide two integers and obtain the quotient. In every case, we need to check for division by 0, so we write a function named Quotient that returns the quotient of any two integers unless the denominator is 0:

```
int Quotient(int numer, int denom)
{
   if (denom != 0)
      return numer / denom;
   else
      // What to do?
}
```

We are faced with a problem: What should this function do if the denominator is 0? This is not an easy question to answer. Here are some possibilities, none of which is entirely satisfactory:

- 1. Don't perform the division, and silently return to the calling code.
- 2. Print an error message and return an arbitrary integer value.
- 3. Return a special value such as –9999 to the caller as a signal that something went wrong.
- 4. Rewrite the function with a third parameter, a Boolean flag indicating success or failure.
- 5. Print an error message and halt the program.
