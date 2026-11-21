+   a. an array of integers
+   b. a record in a database
+   c. a database
+   d. an implicitly typed collection

19. Consider the following code. In this example, x is _______.

```
var cheapProducts =
    from p in this.abcCompany.tblProducts
    where p.Price < MAX
    select p.Description;
foreach (var x in cheapProducts)
    listBox1.Items.Add(x);
```

+   a. a row in tblProducts
+   b. a column in tblProducts
+   c. a price
+   d. a description

20. Which of the following is not true of LINQ?

+   a. Average() is an aggregate operator.
+   b. Max() is an aggregate operator.
+   c. You can use the orderby operator to sort data.
+   d. You can use the groupby operator to group data.

# EXERCISES

1. Create a program that holds an array of 10 integers. Prompt the user for and accept a value
for each integer. Use LINQ statements to sort the integers in descending order and display
them. Save the program as **LinqIntegersDemo.cs**.

2. Create a program that holds an array of eight integers. Prompt the user for and accept
a value for each integer. Use LINQ statements to group the integers into two groups (even
and odd), and then display each group. Figure 14-49 shows a typical execution. Save the
program as **EvenAndOdd.cs**.

![](bbox=[0.02, 0.72, 0.43, 0.89])

Figure 14-49 Typical execution of EvenAndOdd program