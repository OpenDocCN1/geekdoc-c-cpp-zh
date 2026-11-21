

## 如何插入、更新和删除数据

除了使用 Entity Framework 检索数据外，还可以使用它来插入、更新和删除数据。你将在接下来的三个主题中学习如何执行这些操作。

## 如何更新现有行

要修改数据库中现有行的数据，请使用图 24-10 中所示的技术。首先，必须检索要修改的行。例如，此图顶部的 LINQ 查询将检索指定 CustomerID 的客户。

检索行后，可以修改实体对象中的数据，如本图第二个示例所示。此代码仅将文本框中获取的新值分配给 Customer 对象的 Name 和 City 属性。然后，当调用上下文对象的 SaveChanges 方法时（如本图最后一个示例所示），更改将保存到数据库。

如果需要，还可以更改子对象的父对象。例如，如果需要将发票分配给不同的客户，可以使用类似于第三个示例中的代码。但同样，更改不会被应用，直到调用 SaveChanges 方法。

## 如何删除现有行

图 24-10 还显示了如何从数据库中删除现有行。首先，检索要删除的行，就像修改行时一样。在本图的第四个示例中，将检索指定 ID 的发票。

检索要删除的对象后，调用包含该对象的集合的 Remove 方法，并将该对象作为参数传递。第五个示例对此进行了说明。在此，查询检索的 Invoice 对象被标记为删除。最后，调用对象上下文的 SaveChanges 方法以实际删除该行。

在大多数情况下，当删除与数据库中其他行具有一对多关系的行时，你还会希望删除相关行。如果数据库中的外键关系支持将删除操作级联到相关行，则此操作会自动完成。

但是，即使数据库不支持级联删除，你仍然可以删除相关行。一种方法是使用 Include 方法，如第四个示例所示，其中我包含了所选发票的 InvoiceLineItems。此代码与你在上一个图中看到的 Include 示例类似。一旦这些行项目加载到对象上下文中，当你调用 SaveChanges 方法时，它们将与父对象一起被删除。

## 从 MMABooks 数据库检索客户行的代码

```
var selectedCustomer =
(from customer in mmaBooks.Customers
where customer.CustomerID == CustomerID
select customer).Single();
```

## 修改客户行中数据的代码

```
selectedCustomer.Name = txtName.Text;
selectedCustomer.City = txtCity.Text;
```

## 将发票分配给不同客户的代码

```
int invoiceID = Convert.ToInt32(txtInvoiceID.Text);
var selectedInvoice = (from invoice in mmaBooks.Invoices
where invoice.InvoiceID == invoiceID
select invoice).Single();
selectedInvoice.Customer = selectedCustomer;
```

## 检索发票行及其相关行项目行的代码

```
var selectedInvoice =
(from invoice in mmaBooks.Invoices.Include("InvoiceLineItems")
where invoice.InvoiceID == Convert.ToInt32(txtInvoiceID.Text)
select invoice).Single();
```

## 将 Invoice 对象标记为删除的语句

```
mmaBooks.Invoices.Remove(selectedInvoice);
```

## 将更改保存到数据库的语句

```
mmaBooks.SaveChanges();
```

## 说明

- 要修改数据库中的行，请检索该行并将其存储在从实体数据模型中的类创建的对象中。然后，为对象的属性分配新值。最后，执行对象上下文的 SaveChanges 方法。
- 要从数据库中删除行，请检索该行并将其存储在从实体数据模型中的类创建的对象中。然后，执行包含该对象的集合的 Remove 方法以将对象标记为删除。最后，执行对象上下文的 SaveChanges 方法以确认删除。
- 如果要连同父对象一起删除子对象，可以通过加载子对象来实现。然后，当执行 SaveChanges 方法时，对象和数据库中的相关行将被删除。
- 如果数据库中的外键关系支持级联删除，则不需要加载子对象即可删除数据库中的相关行。
- 当执行 SaveChanges 方法时，Entity Framework 将为每个要更新或删除的对象生成相应的 SQL Update 或 Delete 语句，然后将这些语句传递给数据库进行处理。

## 如何添加新行

要向数据库添加新行，首先使用标准技术从实体类创建对象。例如，图 24-11 中的第一个示例首先使用对象初始化器从 Invoice 实体创建 Invoice 对象。请注意，此处未为 InvoiceID 列分配任何值，因为其值由数据库生成。

创建新对象后，需要将其添加到对象上下文中的对象集合。为此，请使用集合的 Add 方法并指定要添加的对象。在此示例中，Add 方法用于将 Invoice 对象添加到 Invoices 集合。然后，调用 SaveChanges 方法以更新数据库。

本图中的第二个示例显示了如何添加一对多关系中多方的对象。在此，为第一个示例中创建的发票添加了一个行项目。在此情况下，父发票已添加到对象上下文的 Invoices 集合中，并且发票已保存到数据库。因此，InvoiceID 可从 Invoice 对象中获取，你可以在创建行项目时引用它。

与第一个示例一样，创建 InvoiceLineItem 对象后，使用 InvoiceLineItems 集合的 Add 方法将新行项目添加到该集合。然后，当调用 SaveChanges 方法时，行项目将添加到数据库。

引用 InvoiceLineItems 集合的另一种方法是通过新发票的导航属性。本示例中的最后一条语句对此进行了说明。该语句获取新发票的发票行项目集合，然后使用 Add 方法将新行项目添加到该集合。

## 创建新 Invoice 对象的代码

```
Invoice newInvoice = new Invoice { CustomerID = 14,
InvoiceDate = new DateTime(2016, 01, 04), ProductTotal = 156.00m,
SalesTax = 11.70m, Shipping = 6.25m, InvoiceTotal = 173.95m };
```

## 将对象添加到 Invoices 集合
并更新数据库的代码

```
mmaBooks.Invoices.Add(newInvoice);
mmaBooks.SaveChanges();
```

## 创建新 InvoiceLineItem 对象的代码

```
InvoiceLineItem newLineItem =
new InvoiceLineItem { InvoiceID = newInvoice.InvoiceID,
ProductCode = "A46V", UnitPrice = 57.50m, Quantity = 1,
ItemTotal = 57.50m };
```

## 将对象添加到 InvoiceLineItems 集合
并更新数据库的代码

```
mmaBooks.InvoiceLineItems.Add(newLineItem);
mmaBooks.SaveChanges();
```

## 将对象添加到 InvoiceLineItems 集合的另一种方法

```
newInvoice.InvoiceLineItems.Add(newLineItem);
```

## 说明

- 要向数据库添加行，请创建实体类的实例，并使用标准技术为其属性赋值。然后，使用对象上下文中对象集合的 Add 方法将对象添加到集合。最后，执行对象上下文的 SaveChanges 方法以将更改保存到数据库。
- 如果列的值由数据库生成，则在创建对象时可以为该列指定任何值，只要该值是唯一的即可。也可以省略此值。
- 要插入新对象并添加与父对象相关的子对象，可以先创建父对象，然后使用 SaveChanges 方法。对象上下文随后将了解此新对象，你可以创建并插入与新父对象相关的新子对象。
- 当执行 SaveChanges 方法时，Entity Framework 将为每个添加到对象集合的对象生成 SQL Insert 语句，然后将这些语句传递给数据库进行处理。

