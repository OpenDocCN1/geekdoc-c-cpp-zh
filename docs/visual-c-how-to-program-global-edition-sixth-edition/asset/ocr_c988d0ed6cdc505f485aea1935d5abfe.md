# Ordering the Books By Title

Lines 40–41 invoke the OrderBy extension method on dbcontext.Titles.Local to order the Title objects by their Title1 property values. As we mentioned previously, the IDE renamed the Title column of the database’s Titles table as Title1 in the generated Title entity data model class to avoid a naming conflict with the class’s name. Recall that Local returns an ObservableCollection<T> containing the row objects of the specified table—in this case, Local returns an ObservableCollection<Title>. When you invoke OrderBy on an ObservableCollection<T>, the method returns an IOrderedEnumerable<T>. We assign that object to the titleBindingSource’s DataSource property. When the DataSource property changes, the DataGridView iterates through the contents of the IEnumerable<T> and displays the data.

# Selecting Books with 2016 Copyright

Lines 46–49 filter the titles displayed by using the Where extension method with the lambda expression displayed below.

```
book >> book.Copyright == "2016"
```

as an argument. The Where extension method expects as its parameter a Func delegate representing a method that receives one parameter and returns a bool indicating whether the method’s argument matches the specified criteria. The lambda expression used here takes one Title object (named book) as its parameter and uses it to check whether the given Title’s Copyright property (a string in the database) is equal to 2014. A lambda expression that’s used with the Where extension method must return a bool value. Only Title objects for which this lambda expression returns true will be selected. We use OrderBy to order the results by the Title property so the books are displayed in ascending order by title. The type of the lambda’s book parameter is inferred from dbcontext.Titles.Local, which contains Title objects. As soon as the titleBindingSource’s DataSource property changes, the DataGridView is updated with the query results.

# Selecting Books with Titles That End in “How to Program”

Lines 54–58 filter the titles displayed by using the Where extension method with the lambda expression displayed below.

```
book >> book.Title1.EndsWith("How to Program")
```

as an argument. This lambda expression takes one Title object (named book) as its parameter and uses it to check whether the given Title’s Title1 property value ends with “How to Program”. The expression books.Title1 returns the string stored in that property, then we use the string class’s EndsWith method to perform the test. We order the results by the Title1 property so the books are displayed in ascending order by title.

# 22.7 Retrieving Data from Multiple Tables with LINQ

In this section, you’ll perform LINQ to Entities queries using the LINQ query syntax that was introduced in Chapter 9. In particular, you’ll learn how to obtain query results that combine data from multiple tables (Figs. 22.27–22.29). The Joining Tables with LINQ app uses LINQ to Entities to combine and organize data from multiple tables, and shows the results of queries that perform the following tasks: