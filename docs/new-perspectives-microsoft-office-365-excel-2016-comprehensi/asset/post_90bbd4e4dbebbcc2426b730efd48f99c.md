
## Checking Formulas for Matching Parentheses

A common problem when creating formulas is mismatched parentheses. As you write a formula, you should verify that you enclosed the correct argument, function, or term within the parentheses of the formula you are creating. This is especially important when you develop a complex formula that includes many parentheses, such as a nested IF function. Excel color-codes the parentheses as you build a formula so you can quickly determine whether the formula includes complete pairs of them. You can also verify that the formula includes matching pairs of parentheses by selecting the cell with the formula and then clicking in the formula bar. Press the right arrow key to move the insertion point through the formula one character at a time. When the insertion point moves across one parenthesis, its matching parenthesis is also highlighted briefly. This color-coding helps you ensure that all parentheses in a formula are paired (opening and closing parentheses).

By using cell references to input values rather than including constants in formulas, you make a worksheet more flexible and easier to update. The executive team has increased the bonus for employees with 10 or more years of service from $500 to $750. Vanessa asks you to update this bonus amount so the employee bonuses will be current.

## To update the bonus amount for years of service >=10:

1. Go to the Data Tables worksheet.
2. In cell B19, enter 750. The new bonus amount is entered in the data table.
3. Go to the Employee Data worksheet.
4. In the Bonus Amount column, observe that the bonus amount for all employees who have 10 or more years of service is now $750.

## Using LOOKUP Functions

Recall that lookup functions allow you to find values in a table of data and insert them in another worksheet location. For example, you might enter a product table in a worksheet that includes the product ID, product name, and price of all products a company sells. You could then use this product table to build an invoice in another worksheet by entering a product ID and having Excel look up the product name and price, and insert these values in the invoice. The table that stores the data you want to retrieve is called a lookup table.

Both the VLOOKUP and HLOOKUP functions are used to return a value from a lookup table. The VLOOKUP function always searches for a value in the first column of the lookup table. The HLOOKUP function always searches for a value in the first row of the lookup table. Both these functions can retrieve a value from lookup tables designed for exact match or approximate match lookups. Recall that an exact match lookup occurs when the lookup value must match one of the values in the first column (or row) of the lookup table. An approximate match lookup occurs when the lookup value is found within a range of numbers in the first column (or row) of the lookup table. Which function you use depends on how the data is arranged in the lookup table. If the first column of the lookup table is searched, then use VLOOKUP; if the first row of the lookup table is searched, then use HLOOKUP.

At MBHC, all products have a supplier based on the product category. The supplier for dressmaking and quilting is Fabric Stores, the supplier for floral crafting is Silk Flowers, the supplier for jewelry making is Stones and Glass, the supplier for model ship and train building is Hobby Warehouse, and the supplier for yarn crafting is Yarn House. If a product can be supplied by many sources and is located in all stores it will have a product category of All. You could determine the supplier for a product by using several nested IF functions. However, a simpler approach is to use a lookup function.

You can use the Product Suppliers data shown in Figure 8-21 as an exact match lookup table. The lookup table includes the product categories and their corresponding suppliers. To retrieve the product supplier, Excel moves down the first column in the Product Suppliers lookup table until it finds the category that matches the product category of the product. Then it moves to the second column in the lookup table to locate the supplier, which is then displayed in the cell where the lookup formula is entered or used as part of a calculation. If the product category code doesn't match one of the values in the first column of the Product Suppliers table (spelling or spaces are different), the #N/A error value is displayed. For example, to find the return value for the Floral Crafting lookup value, Excel searches the first column of the lookup table until it finds the exact match value for the Floral Crafting entry is found. Then, Excel moves to the second column of the lookup table to locate the corresponding return value, which is Silk Flowers, in this case.

![](img/bfb362756a85d7209eea121a5a434438_524_0.png)

Lookup tables can also be constructed as approximate match lookups. A discount based on the quantity of items purchased where each discount covers a range of units purchased is an example of an approximate match lookup. Figure 8-22 shows the approximate match lookup table for these quantity discounts. In this example, purchases of fewer than 25 units receive no discount, purchases between 25 and 99 units receive a 2 percent discount, purchases of between 100 and 499 units receive a 3 percent discount, and purchases of 500 or more units receive a 4 percent discount. For example, to find the quantity discount for a purchase of 55 units, Excel searches the first column of the lookup table until it finds the largest value that is less than or equal to 55 (the lookup value), which is 25 in this example. Then, Excel moves to the second column of the lookup table and returns 2 percent as the quantity discount.

## Figure 8-22 Approximate match lookup table

![](img/bfb362756a85d7209eea121a5a434438_525_0.png)

## Using the VLOOKUP Function to Find an Exact Match

To retrieve the correct value from the lookup table, you use the VLOOKUP function. Recall that the VLOOKUP function searches vertically down the first column of the lookup table for the value you entered and then retrieves the corresponding value from another column of the table. The VLOOKUP function has the syntax:

```
VLOOKUP(lookup_value,table_array,col_index_num,[range_lookup])
```

where lookup_value is the value, cell reference, defined name, or structured reference you want to search for in the first column of the lookup table; table_array is a range reference, a defined name, or the name of an Excel table that is the lookup table; col_index_num is the number of the column in the lookup table that contains the value you want to return; and range_lookup indicates whether the lookup table is an exact match (FALSE) or an approximate match (TRUE). The range_lookup argument is optional; if you don’t include a range_lookup value, the value is considered TRUE (an approximate match).

You’ll use the VLOOKUP function to identify the product supplier because you can search the values in the first column of the lookup table. You can use the range reference (the range A8:B14 on the Data Tables worksheet) or the defined name Product_Suppliers when you reference a lookup table in the VLOOKUP formula to determine the product supplier for a product on the Product Data worksheet:

```
Range reference =VLOOKUP(B2,'Data Tables'!$A$8:$B$14,2,FALSE)
```

```
Defined name =VLOOKUP(B2,Product_Suppliers,2,FALSE)
```

Both of these formulas use the VLOOKUP function to search for the product’s supplier using the product category, column B in the Product Data worksheet, and the Product Suppliers lookup table in the Data Tables worksheet. The lookup uses the value in column B of the Product Data worksheet to find the matching product category in first column of the Product Suppliers lookup table (the range A8:B14 in the Data Tables worksheet) and then return the corresponding value from the second column of the lookup table, which shows the supplier. The formulas use FALSE as the range_lookup argument because you want the lookup value to exactly match a value in the first column of the lookup table.

Vanessa wants you to enter the VLOOKUP function using the defined name to reference the lookup table in the VLOOKUP function so she can easily determine what’s included in the function. This is also simpler than entering range references, and you don’t need to change the reference to an absolute reference.

- **To find an exact match in the Product Suppliers table using the VLOOKUP function:**
  1. Go to the Product Data worksheet.
  2. In cell D1, enter Supplier Name. The table expands to include the new column.
