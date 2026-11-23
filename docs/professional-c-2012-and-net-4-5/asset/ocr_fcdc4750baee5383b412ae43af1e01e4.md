# # Model Builder

Using only attributes to customize the generated tables and columns, you fast reach the limitations. There’s a much more flexible option: using the model builder. The model builder offers a fluid API to customize tables, columns, and relationships.

Using the Code First development model you can get access to the model builder features with the DbModelBuilder class. With a context class deriving from DbContext you can override the method OnModelCreating. The method is invoked on creation of the database model. With this method, a model builder of type DbModelBuilder is received. With the model builder you can rename properties, change property types, define constraints, build relations, and do a lot more customization.

In the following code snippet (code file CodeFirst/MenuContext.cs), for the Menus table the Price column is changed to be of type money, the Price column of type date. The text column is changed to have a maximum string length of 40, and it is set to required. The model builder uses a fluent API. The method Entity returns a EntityTypeConfiguration. Using the result of the Entity method, other methods of the EntityTypeConfiguration can be used. Using the Price property as a result of the Lambda expression with the Property method, this method returns a DecimalPropertyConfiguration. Using this, you can invoke the HasColumnType method, which sets the type for the database column to money. The HasColumnType method again returns a DecimalPropertyConfiguration, and it would be possible to continue there and invoke other methods for configuring the column.

As shown earlier for the MenuCard property in the Menu class, by default a foreign key named MenuCard_Id was created. Now the Menu class is extended by adding the property MenuCardId of type int. To use this property as a foreign key, the HasForeignKey method is used to assign the foreign key to the MenuCardId property. The last statement in the method OnModelCreating sets a cascading delete on the MenusCards table. If a row in the MenusCards table is deleted, all the menus with this ID should be deleted:

```
```csharp
protected override void OnModelCreating(DbModelBuilder modelBuilder)
{
    modelBuilder.Entity<Menu>().Property(m => m.Price).HasColumnType("money");
    modelBuilder.Entity<Menu>().Property(m => m.Day).HasColumnType("date");
    modelBuilder.Entity<Menu>().Property(m => m.Text).HasMaxLength(40);

    modelBuilder.Entity<MenuCard>().Property(m => m.Text).HasMaxLength(40);

    modelBuilder.Entity<Menu>().HasRequired(m => m.MenuCard)
        .WithMany(c => c.Menus).HasForeignKey(m => m.MenuCardId);
    modelBuilder.Entity<MenuCard>().Property(c => c.Text).HasMaxLength(30)
        .IsRequired();
    modelBuilder.Entity<MenuCard>().HasMany(c => c.Menus).WithRequired()
        .WillCascadeOnDelete();
}
```
```

# # SUMMARY

This chapter introduced you to the features of the ADO.NET Entity Framework, which is based on mapping that is defined by CSDL, MSL, and SSDL—XML information that describes the entities, the mapping, and the database schema. Using this mapping technique, you can create different relation types to map entity classes to database tables.

You’ve learned how the object context keeps knowledge about entities retrieved and updated, and how changes can be written to the store. You’ve also seen how using POCO objects enables you to use an existing object library to map the objects to the database, and how Code First enables a database to be created on the fly, with mapping information based on conventions.

LINQ to Entities is a facet of the ADO.NET Entity Framework that enables you to use the new query syntax to access entities.

The next chapter is on using XML as data source, creating and querying XML with LINQ to XML.