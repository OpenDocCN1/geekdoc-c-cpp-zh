```
#region Extensibility Method Definitions
    partial void OnLoaded();
    partial void OnValidate(System.Data.Linq.ChangeAction action);
    partial void OnCreated();
    partial void OnIdChanging(int value);
    partial void OnIdChanged();
    partial void OnNameChanging(string value);
    partial void OnNameChanged();
    partial void OncaloriesChanging(System.Nullable<double> value);
    partial void OncaloriesChanged();
    partial void OnProteinChanging(System.Nullable<double> value);
    partial void OnProteinChanged();
    partial void OncarbohydrateChanging(System.Nullable<double> value);
    partial void OncarbohydrateChanged();
    partial void OnfatChanging(System.Nullable<double> value);
    partial void OnfatChanged();
#endregion
```

Code snippet Foods.designer.cs located in the LINQtoSQLSample project

By overriding the OnValidate method, you can easily add custom validation logic to the generated entity. Let's say a user has created a new food that needs to be added to the database. You would want to ensure that a food name has been entered on the object. The OnValidate method provides a System.Data.Linq.ChangeAction enumeration that will tell you what operation is about to be performed on the object. An example of this is illustrated in the following code:

```
partial void OnValidate(ChangeAction action)
{
    If (!ValidateFood(this))
        throw new ApplicationException("Validation failed for custom food");
}
```

In this example, a ValidateFood method is called and, if validation fails, an ApplicationException is thrown preventing the new food from being persisted to the database.

In order to access these entity classes you need to make use of the generated DataContext object. Once you create an instance of this object, you can easily use LINQ queries to access the requested data. The beauty of this is that the DataContext takes care of opening and closing the database connection as well as generating all of the necessary T-SQL statements that are required to retrieve the requested data. This is the most significant feature of using one of these newer ORM technologies as your data access layer. Instead of creating complex SQL queries, you can concentrate on requesting data in a much more object-oriented manner. For example, with a relatively simple LINQ query, you can easily retrieve all of the foods in the database that include the word "RICE":

```
public List<food> SearchFoods()
{
    List<food> foods = new List<food>();
    using (FoodsDataContext context = new FoodsDataContext())
    {
        var result = (from f in context.foods
                      where f.name.ToUpper().Contains("RICE")
```