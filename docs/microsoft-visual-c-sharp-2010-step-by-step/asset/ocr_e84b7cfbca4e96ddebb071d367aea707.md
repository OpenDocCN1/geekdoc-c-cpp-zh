```
new { CompanyName = "Grand Industries", City = "London",
 Country = "United Kingdom" },
 new { CompanyName = "Distant Inn", City = "Tetbury", Country = "United Kingdom" }
 };
```

> **Note** The following sections—"Selecting Data," "Filtering Data," "Ordering, Grouping, and Aggregating Data," and "Joining Data"—show you the basic capabilities and syntax for querying data by using LINQ methods. The syntax can become a little complex at times, and you will see when you reach the section "Using Query Operators" that it is not actually necessary to remember how the syntax all works. However, it is useful for you to at least take a look at the following sections so that you can fully appreciate how the query operators provided with C# perform their tasks.

# Selecting Data

Suppose you want to display a list comprising the first name of each customer in the customers array. You can achieve this task with the following code:

```
IEnumerable<string> customerFirstNames =
 customers.Select(cust => cust.FirstName);
 foreach (string name in customerFirstNames)
 {
 Console.WriteLine(name);
 }
```

Although this block of code is quite short, it does a lot, and it requires a degree of explanation, starting with the use of the Select method of the customers array.

The Select method enables you to retrieve specific data from the array—in this case, just the value in the FirstName field of each item in the array. How does it work? The parameter to the Select method is actually another method that takes a row from the customers array and returns the selected data from that row. You can define your own custom method to perform this task, but the simplest mechanism is to use a lambda expression to define an anonymous method, as shown in the preceding example. There are three important things that you need to understand at this point:

+   The variable cust is the parameter passed in to the method. You can think of cust as an alias for each row in the customers array. The compiler deduces this from the fact that you are calling the Select method on the customers array. You can use any C# identifier in place of cust.

+   The Select method does not actually retrieve the data at this time; it simply returns an enumerable object that will fetch the data identified by the Select method when you iterate over it later. We will return to this aspect of LINQ in the section "LINQ and Deferred Evaluation" later in this chapter.