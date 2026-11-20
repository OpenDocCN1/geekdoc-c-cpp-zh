+   25. How many parameters are required to overload the pre-increment operator for a class as a member function? (6)

+   26. How many parameters are required to overload the pre-increment operator for a class as a friend function? (6)

+   27. How many parameters are required to overload the post-increment operator for a class as a member function? (6)

+   28. How many parameters are required to overload the post-increment operator for a class as a friend function? (6)

+   29. Let a + ib be a complex number. The conjugate of a + ib is a – ib, and the absolute value of a + ib is √ a2 + b2. Extend the definition of the class complex Type of the Programming Example: Complex Numbers by overloading the operators ~ and ! as member functions so that ~ returns the conjugate of a complex number and ! returns the absolute value. Also, write the definitions of these operator functions. (6)

+   30. Redo Exercise 29 so that the operators ~ and ! are overloaded as non-member functions. (6)

+   31. When should a class overload the assignment operator and define the copy constructor? (7)

+   32. What are the three things that you must do for classes with pointer member variables. (7)

+   33. Find the error(s) in the following code: (8, 9)

```
template <class T> //Line 1
class string //Line 2
{
    .
    .
    .
};

string<int> s1; //Line 3
string<T> s2; //Line 4
```

+   34. Consider the following declaration: (8, 9)

```
template <class T>
class string
{
    .
    .
    .
private:
    type a;
    type b;
};
```

+   a. Write a statement that declares sObj to be an object of type string such that the private member variables a and b are of type int.

+   b. Write a statement that shows the declaration in the class string to overload the operator == as a member function.