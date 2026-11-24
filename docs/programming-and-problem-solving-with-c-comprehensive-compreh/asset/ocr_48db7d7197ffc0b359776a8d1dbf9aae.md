other types—that is, by writing the name of the data type and then an identifier:

```
bool dataOK; // True if the Input data is valid
bool done; // True if the process is done
bool taxable; // True if the Item has sales tax
```

Each variable of type **bool** can contain one of two values: **true** or **false**. It's important to understand right from the beginning that **true** and **false** are not variable names and they are not strings. They are special constants in C++ and, in fact, are reserved words.

# ## Logical Expressions

In programming languages, assertions take the form of *logical expressions* (also called *Boolean expressions*). Just as an arithmetic expression is made up of numeric values and operations, so a logical expression is made up of logical values and operations. Every logical expression has one of two values: true or false.

+   - A Boolean variable or constant
+   - An expression followed by a relational operator followed by an expression A logical expression followed by a logical operator followed by a logical expression Let's look at each of these in detail.

# ## Boolean Variables and Constants

As we have seen, a Boolean variable is a variable declared to be of type **bool**, and it can contain either the value **true** or the value **false**. For example, if **dataOK** is a Boolean variable, then **dataOK = true;** is a valid assignment statement.

# ## Relational Operators

Another way of assigning a value to a Boolean variable is to set it equal to the result of comparing two expressions with a *relational operator*. Relational operators test a relationship between two values.

Let's look at an example. In the following program fragment, **lessThan** is a Boolean variable and **i** and **j** are **int** variables:

```
cin >> i >> j;
lessThan = (i < j); // Compare i and j with the "less than"
// relational operator, and assign the
// resulting Boolean value to lessThan
```