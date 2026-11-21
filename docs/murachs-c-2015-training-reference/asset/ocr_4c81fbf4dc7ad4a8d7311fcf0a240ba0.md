# How lambda expressions work

If you’ve read chapter 13, you already know how to use lambda expressions with delegates. In case you haven’t read that chapter, though, figure 23-9 summarizes the concepts for working with lambda expressions.

In short, a lambda expression is a function without a name that evaluates an expression and returns its value. As shown in this figure, the syntax of a lambda expression consists of a parameter list followed by the lambda operator (=>, read as “goes to”) and an expression. Note that if the lambda expression uses a single parameter, the parentheses can be omitted.

To use a lambda expression, you assign it to a delegate type, which specifies the signature of a method. The first example in this figure illustrates how this works. Here, the first statement defines a delegate type named compareDel that accepts a decimal value and returns a Boolean value. Then, the second statement declares a delegate of that type named invoiceOver150 and assigns a lambda expression to it. In this case, the lambda expression checks if a decimal parameter named total is greater than 150. If so, the expression will return a true value. Otherwise, it will return a false value.

In this example, the lambda expression is assigned to a variable. Then, in the code that executes the lambda expression, that variable is used to refer to the lambda expression and pass in the decimal value. When you use lambda expressions with LINQ, however, you code them inline as you’ll see next.

# How to use lambda expressions with extension methods

Several of the extension methods that are used to implement LINQ define one or more parameters that accept lambda expressions. Like the invoiceOver150 variable you saw in the last example, these parameters represent delegates that specify the signature of a method. For example, the second parameter of the Where method is defined as a delegate that accepts a function with two parameters. The first parameter is the source element, and the second parameter is a Boolean expression.

The second example in figure 23-9 should help you understand how this works. Here, the query uses extension methods and lambda expressions instead of C# clauses. As you review this query, remember that when you use an extension method, you execute it on an instance of the data type it extends. In this case, the extension methods are executed on the invoiceList object, which is an Enumerable type.

The query shown here uses four extension methods, and each method accepts a lambda expression that identifies two parameters. In each case, the first parameter is the source element, which is an invoice in this example. Then, the second parameter of the lambda expression for the Where method is a Boolean expression, the second parameter for the OrderBy and ThenByDescending methods is an expression that specifies the field that’s used for sorting, and the second parameter for the Select method is an object that identifies the values to be returned by the query.