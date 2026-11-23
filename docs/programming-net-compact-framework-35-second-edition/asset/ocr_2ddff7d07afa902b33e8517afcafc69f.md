application synchronizes order data for one employee with the Northwind database. In the publication definition, a row filter specifies that only order information for the employee who is performing the synchronization should be delivered to the device. Our definition of “order information” is illustrated by the SQL Server data diagram in Figure 8.11. Thus, our publication includes the employee row, all orders related to that employee, all customers and order details connected to those orders, and all products for the order details. We included only those columns we determined to be essential to our application.

Our publication (and therefore the data delivered to the device) is a four-way subset of the host database; it contains some of the tables, some of the columns, some of the rows, and some of the constraints of the Northwind database. Each of these reductions in content places limitations on the modifications that the application can make to that data on the device.

For the sake of illustration, the employee named Nancy Davolio is performing the synchronization, unless otherwise stated.

Table 8.3 relates publication design decisions with their impacts on the application.

| EmployeeID | LastName | FirstName | Title | TitleOfCourtesy | BirthDate | HireDate | Address | City | Region | PostalCode | Country | ReportsTo |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | | | |

| ProductID | ProductName | SupplierID | CategoryID | QuantityPerUnit | UnitPrice | UnitsInStock | UnitsOnOrder | ReorderLevel | Discontinued | rowguid |
|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | |

| CustomerID | CompanyName | ContactName | ContactTitle | Address | City | Region | PostalCode | Country | Phone | Fax | rowguid |
|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | | |

| OrderID | CustomerID | EmployeeID | OrderDate | RequiredDate | ShippedDate | ShipVia | Freight | ShipName | ShipAddress | ShipCity | ShipRegion | ShipPostalCode |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | | | |

| OrderID | ProductID | UnitPrice | Quantity | Discount | rowguid |
|---|---|---|---|---|---|
| | | | | | |

# FIGURE 8.11: Tables to Be Included in the Sample Publication