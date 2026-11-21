![](bbox=[0.195, 0.105, 0.705, 0.235])

Figure 7-36 Output of the AddBooks program

> Because each addition operation returns a `Book`, it is possible to chain addition in a statement such as `collection = book1 + book2 + book3;` (assuming all the variables have been declared to be `Book` objects). In this example, `book1 + book2` would be added, returning a temporary `Book`. Then the temporary `Book` and `book3` would be added, returning a different temporary `Book` that would be assigned to `collection`.

In the `Book` class, it took many statements to overload the operator; however, in the client class, just typing `a + b` between objects allows a programmer to use the objects and operator intuitively. You could write any statements you wanted within the operator method. However, for clarity, you should write statements that intuitively have the same meaning as the common use of the operator. For example, although you could overload the `operator*()` method to display a `Book`'s title and price instead of performing multiplication, it would be a bad programming technique.

> When you overload an operator in a class, at least one argument to the method must be a member of the class. In other words, within the `Book` class, you can overload `operator*()` to multiply a `Book` by an integer, but you cannot overload `operator*()` to multiply a `double` by an integer.

+   1. All `&` operators can be overloaded for a class.
+   2. You cannot overload an operator for a built-in data type.
+   3. Some operators must be overloaded in pairs.

# DECLARING AN ARRAY OF OBJECTS

Just as you can declare arrays of integers or doubles, you can declare arrays that hold elements of any type, including objects. For example, Figure 7-37 shows an abbreviated `Employee` class that contains just one property named `IdNumber`, which gets and sets an implied `idNumber` field.