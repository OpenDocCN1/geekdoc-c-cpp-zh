# # Following the switch Statement Rules

The switch statement is very useful, but unfortunately, you can’t always use it when you might like to. Any switch statement you write must adhere to the following rules:

+   - You can use switch only on primitive data types, such as int or string. With any other types (including float and double), you have to use an if statement.
+   - The case labels must be constant expressions, such as 42 or “42”. If you need to calculate your case label values at run time, you must use an if statement.
+   - The case labels must be unique expressions. In other words, two case labels cannot have the same value.
+   - You can specify that you want to run the same statements for more than one value by providing a list of case labels and no intervening statements, in which case the code for the final label in the list is executed for all cases in that list. However, if a label has one or more associated statements, execution cannot fall through to subsequent labels, and the compiler generates an error. For example:

```
```csharp
switch (trumps)
{
    case Hearts :
    case Diamonds :    // Fall-through allowed – no code between labels
        color = “Red”;    // Code executed for Hearts and Diamonds
        break;
    case Clubs :
        color = “Black”;
    case Spades :    // Error – code between labels
        color = “Black”;
        break;
}
```
```

Note The break statement is the most common way to stop fall-through, but you can also use a return statement or a throw statement. The throw statement is described in Chapter 6, “Managing Errors and Exceptions.”

# ## switch Fall-Through Rules

Because you cannot accidentally fall through from one case label to the next if there is any intervening code, you can freely rearrange the sections of a switch statement without affecting its meaning (including the default label, which by convention is usually placed as the last label but does not have to be).