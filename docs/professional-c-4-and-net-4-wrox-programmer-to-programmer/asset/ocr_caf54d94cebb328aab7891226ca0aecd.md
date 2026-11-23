# The Table<TEntity> Object

The Table<TEntity> object is a representation of the tables that you are working with from the database. For instance, you saw the use of the Product class, which is a Table<Product> instance. As you see throughout this chapter, a number of methods are available from the Table<TEntity> object. Some of these methods are defined in the following table.

| METHOD | DESCRIPTION |
| :--- | :--- |
| Attach | Allows you to attach an entity to the DataContext instance. |
| AttachAll | Allows you to attach a collection of entities to the DataContext instance. |
| DeleteAllOnSubmit<TSubEntity> | Allows you to put all the pending actions into a state of being ready for deletion. Everything here is enacted when the SubmitChanges() method is called from the DataContext object. |
| DeleteOnSubmit | Allows you to put a pending action into a state of being ready for deletion. Everything here is enacted when the SubmitChanges() method is called from the DataContext object. |
| GetModifiedMembers | Provides an array of modified objects. You will be able to access their current and changed values. |
| GetNewBindingList | Provides a new list for binding to the data store. |
| GetOriginalEntityState | Provides you an instance of the object as it appeared in its original state. |
| InsertAllOnSubmit<TSubEntity> | Allows you to put all the pending actions into a state of being ready for insertion. Everything here is enacted with the SubmitChanges() method called off of the DataContext object. |
| InsertOnSubmit | Allows you to put a pending action into a state of being ready for insertion. Everything here is enacted when the SubmitChanges() method is called from the DataContext object. |

# WORKING WITHOUT THE O/R DESIGNER

Although the new O/R Designer in Visual Studio 2010 makes the creation of everything you need for LINQ to SQL quite easy, it is important to note that the underlying framework upon which this all rests allows you to do everything from the ground up yourself. This provides the most control over what is actually happening.

# Creating Your Own Custom Object

To accomplish the same task as was accomplished earlier with the Customer table, you need to expose the Customer table yourself via class. The first step is to create a new class in your project called Customer .cs. The code for this class is presented here:

```
using System.Data.Linq.Mapping;

namespace ConsoleApplication1
{
    [Table(Name = "Customers")]
    public class Customer
    {
        [Column(IsPrimaryKey = true)]
        public string CustomerID { get; set; }

        [Column]
        public string CompanyName { get; set; }
```