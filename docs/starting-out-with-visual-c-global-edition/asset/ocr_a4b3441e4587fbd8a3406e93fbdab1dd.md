This statement will search for rows where the Description column is equal to the string "Shirt". Unfortunately, it will find none because there are no rows in which the Description column is equal to "Shirt". However, the word "Shirt" does appear in the Description column of some of the rows. For example, in Figure 11-69 the first row's Description column is "Oxford Cloth Shirt", the second row's Description column is "Polo Shirt", and so forth.

In order to find all the shirts, we need to search for rows where "Shirt" appears as a substring in the Description column. You can perform just such a search using the Like operator. Here is an example of how to use it.

```
Select * From Product Where Description Like '%Shirt%'
```

The Like operator is followed by a string that contains a character pattern. In this example, the character pattern is '%Shirt%'. The % symbol is used as wildcard character. It represents any sequence of zero or more characters. The pattern '%Shirt%' specifies that the string "Shirt" must appear with any sequence of characters before or after it. So, the statement previously shown would return all rows in which the Description column contains the string "Shirt".

Likewise, the following statement will result in all the rows where the Description column starts with the word "Chino":

```
Select * From Product Where Description Like 'Chino%'
```

The underscore character ( _ ) is also used as a wildcard. Unlike the % character, the underscore represents a single character. For example, look at the following statement:

```
Select * From Product Where Product_Number Like '2_-0_'
```

This statement will result in all the rows where the Product_Number column begins with "2", followed by any one character, followed by "-0", followed by any one character.

You can use the Not operator to disqualify a character pattern in a search criteria. For example, suppose you want a list of all the items that are not shirts. The following statement will yield just those results:

```
Select * From Product Where Description Not Like '%Shirt%'
```

# Using And and Or

You can use the And and Or logical operators to specify multiple search criteria in a Where clause. For example, look at the following statement:

```
Select * From Product Where Price > 20.00 And Price < 30.00
```

The And operator requires that both search criteria be true in order for a row to be qualified as a match. The only rows that will be returned from this statement are those where the Price column contains a value that is greater than 20.00 and less than 30.00.

Here's an example that uses the Or operator:

```
Select * From Product Where Description Like '%Shirt%' or Product_Number Like '10-%'
```

The Or operator requires that either of the search criteria be true in order for a row to be qualified as a match. This statement searches for rows where the Description column contains the string "Shirt" at any position or where the Product_Number column starts with "10-".