```
string s("abc");
```

Even if an instance of a class is not explicitly initialized, it is anyway automatically initialized by the default constructor.

To call the default constructor followed by an assignment with a value may be less efficient than to call only a constructor with the same value.

# Increment/decrement operators

**Use prefix increment (**`++`**) or decrement (**`--`**) operators instead of the corresponding postfix operators, if the expression value is not used.**

If the incremented object is of a fundamental type, there is no difference between prefix and postfix operators, but if it is a composite object, the postfix operator causes the creation of a temporary object, while the prefix operator doesn't.

As every object that at present is of a fundamental type may become an instance of a class in the future, it is better to use always the operator that is the most efficient in every case.

Though, if the value of the expression made by the increment or decrement operator is used in a larger expression, it could be expedient to use the postfix operator.

# Assignment composite operators

**Use the assignment composite operators (like in `a += b`) instead of simple operators combined with assignment operators (like in `a = a + b`).**

For example,instead of the following code:

```
string s1("abc");
string s2 = s1 + " " + s1;
```

write the following code:

```
string s1("abc");
string s2 = s1;
```