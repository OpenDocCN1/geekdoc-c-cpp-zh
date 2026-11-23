
Here is the implementation for operator+=. The others are similar.

```cpp
SpreadsheetCell& SpreadsheetCell::operator+=(const SpreadsheetCell& rhs)
{
    set(getValue() + rhs.getValue());
    return *this;
}
```

The shorthand arithmetic operators are combinations of the basic arithmetic and assignment operators. With the previous definitions, you can now write code like this:

```cpp
SpreadsheetCell myCell ( 4 ), aThirdCell ( 2 );
aThirdCell == myCell;
aThirdCell += 5.4;
```

You cannot, however, write code like this (which is a good thing!):

```cpp
5.4 += aThirdCell;
```

NOTE When you have both a normal and a shorthand version of a certain operator, it’s recommended to implement the normal one in terms of the shorthand version to avoid code duplication.

Here’s an example:

```cpp
SpreadsheetCell& SpreadsheetCell::operator+(const SpreadsheetCell& lhs, const SpreadsheetCell& rhs)
{
    auto result { lhs }; // Local copy
    result += rhs; // Forward to +=
    return result;
}
```

## Overloading Comparison Operators

The comparison operators, >, <, <=, >=, ==, and !=, are another useful set of operators to define for your classes. The C++20 standard has brought quite a few changes for these operators and has added the three-way comparison operator, also known as the spaceship operator, <=>, introduced in Chapter 1. To make you appreciate more what has changed since C++20, let’s first start by looking at what you had to do before C++20 and what you still need to do as long as your compiler does not support the three-way comparison operator yet.

## Overloading Comparison Operators Before C++20

Like the basic arithmetic operators, the six pre-C++20 comparison operators should be global functions so that you can use implicit conversion on both the left- and the right-hand side argument of the operator. The comparison operators all return a bool. Of course, you can change the return type, but that’s not recommended.

Here are the declarations, where you have to replace <op> with ==, <, >, !=, <=, and >=, resulting in six functions:

```cpp
class SpreadsheetCell { /* Omitted for brevity */ };

bool operator<op>(const SpreadsheetCell& lhs, const SpreadsheetCell& rhs);
```

Here is the definition of operator==. The others are similar.

```cpp
bool operator==(const SpreadsheetCell& lhs, const SpreadsheetCell& rhs)
{
    return (lhs.getValue() == rhs.getValue());
}
```

> NOTE These overloaded comparison operators are comparing double values. Most of the time, performing equality or inequality tests on floating-point values is not a good idea. You should use an epsilon test, but that falls outside the scope of this book.

In classes with more data members, it might be painful to compare each data member. However, once you've implemented == and <, you can write the rest of the comparison operators in terms of those two. For example, here is a definition of operator> that uses operator<:

```cpp
bool operator>(const SpreadsheetCell& lhs, const SpreadsheetCell& rhs)
{
    return !(lhs < rhs);
}
```

You can use these operators to compare SpreadsheetCells to other SpreadsheetCells, and also to doubles and ints:

```cpp
if (myCell > aThirdCell || myCell < 10) {
    cout << myCell.getValue() << endl;
}
```

As you can see, you need to write six separate functions to support the six comparison operators, and that's only to compare two SpreadsheetCells with each other. With the current six implemented comparison functions, it's possible to compare a SpreadsheetCell with a double because a double argument is implicitly converted to a SpreadsheetCell. As discussed earlier, such implicit conversions might be inefficient, because temporary objects must be created. Just as with operator= earlier, you can avoid this by implementing explicit functions to compare with doubles. For each operator <op>, you would then need the following three overloads:

```cpp
bool operator<op>(const SpreadsheetCell& lhs, const SpreadsheetCell& rhs);
bool operator<op>(double lhs, const SpreadsheetCell& rhs);
bool operator<op>(const SpreadsheetCell& lhs, double rhs);
```

If you want to support all comparison operators, that's a lot of repetitive code to write!

## Overloading Comparison Operators Since C++20

Let's now switch gears and see what C++20 and later versions bring to the table. Starting with C++20, adding support for comparison operators to your classes is simplified a lot. First, it is now actually recommended to implement operator== as a member function of the class instead of a global function. Note also that it's a good idea to add the [[nodiscard]] attribute so the result of the operator cannot be ignored. Here's an example:

```cpp
[[nodiscard]] bool operator==(const SpreadsheetCell& rhs) const;
```

Since C++20, this single operator== overload makes the following comparisons work:

```cpp
if (myCell == 10) { println("myCell == 10"); } if (10 == myCell) { println("10 == myCell"); }
```

An expression such as 10 == myCell is now rewritten by the compiler as myCell == 10 for which the operator== member function can be called. Additionally, by implementing operator==, the compiler automatically adds support for != as well; expressions using != are rewritten to use ==.

Next, to implement support for the full suite of comparison operators, you just need to implement one additional overloaded operator, operator<=>. Once your class has an overload for operator== and <=>, the compiler automatically provides support for all six comparison operators! For the SpreadsheetCell class, operator<=> looks as follows:

```cpp
[[nodiscard]] std::partial_ordering operator<=>(const SpreadsheetCell& rhs) const;
```

> NOTE A compiler will not rewrite == or != comparisons in terms of <=>. This is done to avoid performance issues, as an explicit implementation of operator== is typically more efficient than <=>. For example, take std::string. Its implementation of operator== and != first check the lengths of both strings to compare. If the lengths are different, operator== and != can immediately return false, respectively true, without having to check individual characters. However, operator<=> always has to compare individual characters until it finds two characters that don't match.

The value stored in a SpreadsheetCell is a double. Remember from Chapter 1 that floating-point types only have a partial order, so that's why the overload returns std::partial_ordering. The implementation is straightforward:

```cpp
partial_ordering SpreadsheetCell::operator<=>(const SpreadsheetCell& rhs) const { return getValue() <=> rhs.getValue(); }
```

By implementing operator<=>, the compiler automatically provides support for >, <, <=, and >=, by rewriting expressions using those operators to use <=> instead. For example, an expression such as myCell < aThirdCell is automatically rewritten to something equivalent to std::is_lt(myCell <=> aThirdCell), where is_lt() is a named comparison function; see Chapter 1.

So, by just implementing operator== and operator<=>, the SpreadsheetCell class supports the full set of comparison operators:

```cpp
if (myCell < aThirdCell) { println("myCell < aThirdCell"); }
if (aThirdCell < myCell) { println("aThirdCell < myCell"); }

if (myCell < aThirdCell) { println("myCell < aThirdCell"); }
if (aThirdCell < myCell) { println("aThirdCell < myCell"); }

if (myCell > aThirdCell) { println("myCell > aThirdCell"); }
if (aThirdCell > myCell) { println("aThirdCell > myCell"); }

if (myCell >= aThirdCell) { println("myCell >= aThirdCell"); }
if (aThirdCell >= myCell) { println("aThirdCell >= myCell"); }

if (myCell == aThirdCell) { println("myCell == aThirdCell"); }
if (aThirdCell == myCell) { println("aThirdCell == myCell"); }

if (myCell != aThirdCell) { println("myCell != aThirdCell"); }
if (aThirdCell != myCell) { println("aThirdCell != myCell"); }
```

Since the SpreadsheetCell class supports implicit conversion from double to a SpreadsheetCell, comparisons such as the following are supported as well:

```cpp
if (myCell < 10) { println("myCell < 10"); }
if (10 < myCell) { println("10 < myCell"); }
if (10 == myCell) { println("10 == myCell"); }
```

As with comparing two SpreadsheetCell objects, the compiler rewrites such expressions in terms of operator== and operator<=>, and optionally swaps the order of the arguments. For example, 10 < myCell is rewritten first to something equivalent to is_lt(10 <=> myCell), which won't work because we only have an overload for operator<=> as a member, meaning that the left-hand side argument must be a SpreadsheetCell. Noticing this, the compiler then tries to rewrite the expression to something equivalent to is_gt(myCell <=> 10), which works out fine.

As before, if you want to avoid the slight performance impact of implicit conversions, you can provide specific overloads for doubles. And since C++20, this is not even a lot of work. You only need to provide the following two additional overloaded operators as member functions:

```cpp
[[nodiscard]] bool operator==(double rhs) const;
[[nodiscard]] std::partial_ordering operator<=>(double rhs) const;
```

These are implemented as follows:

```cpp
bool SpreadsheetCell::operator==(double rhs) const
{
    return getValue() == rhs;
}

partial_ordering SpreadsheetCell::operator<=>(double rhs) const
{
    return getValue() <=> rhs;
}
```

## Compiler-Generated Comparison Operators

Looking at the implementation of operator== and <=> for SpreadsheetCell, they simply compare all data members. In such a case, you can reduce the number of lines of code needed even further, as
