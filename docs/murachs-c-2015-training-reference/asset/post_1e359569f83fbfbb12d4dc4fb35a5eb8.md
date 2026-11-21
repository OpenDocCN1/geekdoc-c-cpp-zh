
## The three stages of a query operation

- 1. Get the data source. If the data source is an array, for example, you must declare the array and then assign values to its elements.
- 2. Define the query expression.
- 3. Execute the query to return the results.

## A LINQ query that retrieves data from an array

Code that defines the array

```
int[] numbers = new int[6];
for (int i = 0; i < numbers.Length; i++)
    numbers[i] = i;
```

A statement that defines the query expression

```
var numberList = from number in numbers
    where number % 2 == 0
    orderby number descending
    select number;
```

Code that executes the query

```
string numberDisplay = "";
foreach (var number in numberList)
    numberDisplay += number + "\t\t\n";
MessageBox.Show(numberDisplay, "Sorted Even Numbers");
```

![](img/71238040e6ebdb807ff663de9d2d2b61_752_0.png)

## Description

- • The process described above is called _deferred execution_ because the query isn’t executed when it’s defined. Instead, it’s executed when the application tries to access the individual elements returned by the query, such as when the query is used in a foreach statement.
- • If a query isn’t executed when it’s defined, it’s stored in a _query variable_. In that case, the query variable is implicitly typed as IEnumerable<T> where T is the type of each element. In the example above, the numberList variable is assigned the type IEnumerable<int> since the numbers array contains integers.
- • If a query requires access to the individual elements identified by the query expression, _immediate execution_ occurs. This typically happens when an aggregate value, such as the number of elements in the results, is requested. In that case, the query expression isn’t saved in a query variable.

## How to code query expressions

Now that you have a basic understanding of what a LINQ query is, you need to learn the syntax for coding query expressions. That's what you'll learn in the topics that follow.

### How to identify the data source for a query

To identify the source of data for a query, you use the from clause shown in figure 23-3. As you can see, this clause declares a range variable that will be used to represent each element of the data source, and it names the data source, which must be a collection that implements the IEnumerable or IEnumerable<T> interface. It can also declare a type for the range variable, although the type is usually omitted. If it is omitted, it's determined by the type of elements in the data source.

The first example in this figure shows how to use the from clause with an array of decimals named salesTotals. The first statement in this example declares the array and assigns values to its elements. Then, the second statement defines the query expression, which consists of just the from clause and a select clause. This expression is stored in a query variable named salesList. Finally, a foreach statement loops through the values returned by the query and calculates a sum of those values.

At this point, you should realize that a query expression must always start with a from clause that identifies the data source. That way, C# knows what the source of data for the query is, and it can help you construct the rest of the query based on that data source. In addition, a query expression must end with either a select clause or a group clause. In the example in this figure, the select clause simply indicates that array elements should be returned by the query. Later in this chapter, however, you'll see that you can use the select clause to return just the fields you want from each element of a data source.

The second example in this figure shows how to use the from clause with a generic list of invoices. Here, you can see that the Invoice class consists of a set of auto-implemented properties. Then, the statement that follows creates a list that's based on this class and loads invoices into it using the GetInvoices method of the InvoiceDB class. Note that it's not important for you to know how this method works. All you need to know is that it returns a List<Invoice> object. This object is then assigned to a variable named invoiceList.

The next statement defines the query expression, which includes a from clause that identifies invoiceList as the data source. This expression is assigned to a query variable named invoices. Then, this variable is used in a foreach statement to calculate a sum of the InvoiceTotal fields in the invoices.

You may have noticed in both of the examples in this figure that the variable that's used in the query expression and the variable that's used in the foreach loop have the same name. That makes sense because they both refer to an element in the data source. However, you should know that you don't have to use the same names for these variables. In fact, when you code more sophisticated query expressions, you'll want to use different variable names to indicate the difference between the elements they refer to. That'll make more sense when you see the select clause later in this chapter.

## The syntax of the from clause

```
from [type] elementName in collectionName
```

## An example that uses an array of decimals

## A statement that gets the data source

```
decimal[] salesTotals =
new decimal[4] {1286.45m, 2433.49m, 2893.85m, 2094.53m};
```

## A statement that defines the query expression

```
var salesList = from sales in salesTotals
select sales;
```

## Code that executes the query

```
decimal sum = 0;
foreach (var sales in salesList)
sum += sales;
```

## An example that uses a generic list of invoices as the data source

## The Invoice class

```
public class Invoice
{
public int InvoiceID { get; set; }
public int CustomerID { get; set; }
public DateTime InvoiceDate { get; set; }
public decimal ProductTotal { get; set; }
public decimal SalesTax { get; set; }
public decimal Shipping { get; set; }
public decimal InvoiceTotal { get; set; }
}
```

## A statement that gets the data source

```
List<Invoice> invoiceList = InvoiceDB.GetInvoices();
```

## A statement that defines the query expression

```
var invoices = from invoice in invoiceList
select invoice;
```

## Code that executes the query

```
decimal sum = 0;
foreach (var invoice in invoices)
sum += invoice.InvoiceTotal;
```

## Description

- The from clause identifies the source of data for a query and declares a range variable that's used to represent each element of the data source.
- If the range variable you use in a query expression and the iteration variable you use in the foreach statement that executes the query refer to the same type of elements, you should give them the same name for clarity. Otherwise, you should give them different names to indicate the type of elements they refer to.
- The from clause must be the first clause in a query expression. In addition, a query expression must end with a select clause or a group clause.

## How to filter the results of a query

To filter the results of a query, you use the where clause shown in figure 23-4. On this clause, you specify a condition that an element must meet to be returned by the query. The condition is coded as a Boolean expression like the ones you learned about in chapter 5. The two examples in this figure illustrate how this works.

The where clause in the first example specifies that for an element to be returned from the salesTotals array, its value must be greater than 2000. Notice here that the range variable that's declared by the from clause is used in the where clause to refer to the elements that are returned by the query. Then, the code that executes the query adds the returned values to a string, and the string is then displayed in a message box. If you compare the values that are listed in this message box to the values in the array shown in figure 23-3, you'll see that the value that is less than 2000 has been omitted.

The second example is similar, but it uses the generic list of invoices. Here, the where clause indicates that only those invoices with invoice totals greater than 150 should be returned by the query. Notice again that the range variable that's declared by the from clause is used to refer to the elements that are returned by the query. This time, though, because each element is an Invoice object, the condition on the where clause can refer to a member of that object.
