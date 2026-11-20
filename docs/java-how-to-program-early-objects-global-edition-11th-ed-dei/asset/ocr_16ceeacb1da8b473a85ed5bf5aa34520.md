which returns the ISBN, Title, EditionNumber and Copyright of each book in the Titles table that has a Title ending with “How to Program” and sorts them in ascending order by Title. The query results are shown in Fig. 24.18.

| ISBN | Title | EditionNumber | Copyright |
| :--- | :--- | :--- | :--- |
| 027379339X | Android How to Program | 2 | 2015 |
| 027376843 | C How to Program | 7 | 2013 |
| 0273793292 | C++ How to Program | 9 | 2014 |
| 027364020 | Internet & World Wide Web How to Program | 5 | 2012 |
| 1292018194 | Java How to Program | 10 | 2015 |
| 0273793284 | Visual Basic 2012 How to Program | 6 | 2014 |
| 0273793306 | Visual C# 2012 How to Program | 5 | 2014 |
| 013208371X | Visual C++ 2008 How to Program | 2 | 2008 |

Fig. 24.18 | Sampling of books from table Titles whose titles end with How to Program in ascending order by Title.

# 24.4.4 Merging Data from Multiple Tables: INNER JOIN

Database designers often split related data into separate tables to ensure that a database does not store data redundantly. For example, in the books database, the AuthorISBN table stores the relationship data between authors and their corresponding titles. If we did not separate this information into individual tables, we’d need to include author information with each entry in the Titles table. This would result in the database’s storing duplicate author information for authors who wrote multiple books. Often, it’s necessary to merge data from multiple tables into a single result. Referred to as joining the tables, this is specified by an INNER JOIN operator, which merges rows from two tables by matching values in columns that are common to the tables. The basic form of an INNER JOIN is:

```
SELECT columnName1, columnName2, ...
FROM table1
INNER JOIN table2
ON table1.columnName = table2.columnName
```

The ON clause of the INNER JOIN specifies the columns from each table that are compared to determine which rows are merged—one is a primary key and the other is a foreign key in the tables being joined. For example, the following query produces a list of authors accompanied by the ISBNs for books written by each author:

```
SELECT FirstName, LastName, ISBN
FROM Authors
INNER JOIN AuthorISBN
ON Authors.AuthorID = AuthorISBN.AuthorID
ORDER BY LastName, FirstName
```

The query merges the FirstName and LastName columns from table Authors with the ISBN column from table AuthorISBN, sorting the results in ascending order by LastName