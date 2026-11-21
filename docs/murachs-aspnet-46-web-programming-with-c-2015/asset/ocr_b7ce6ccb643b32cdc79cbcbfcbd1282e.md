# # How to use LINQ to Entities

Once you've created an Entity Data Model, you use LINQ to Entities to work with its classes, properties, and methods. In the topics that follow, you'll learn the basic skills for using LINQ to Entities to retrieve, update, insert, and delete data. You'll also learn how to provide for concurrency.

# ## How to retrieve data from a single table

To use LINQ to Entities, you first create an instance of the object context for the Entity Data Model. This is illustrated by the first example in figure 18-4. Here, the statement creates an instance of the HalloweenEntities context and stores it in a variable named db.

Once you've done that, you can use the properties of this object to refer to the entity collections in the Entity Data Model that are mapped to tables in the database. For instance, in the second example, the query expression uses the Categories property of the object context to retrieve all the items in the Categories table. Then, the query is executed when its ToList method is called.

Similarly, the LINQ query expression in the third example also retrieves all the items from Categories table. In this case, though, the query uses the LINQ syntax to sort the categories by name. As before, the query isn't actually executed until the ToList method is called.

The fourth example shows how you can retrieve the first item with a column value that matches the specified value. In this case, the LINQ query retrieves the product whose productID column has the specified product ID. This query is executed when the FirstOrDefault method is called. This method returns the product if it exists or null if it doesn't.

# ## How to load related objects

As you saw earlier in this chapter, if an entity is related to another entity in the Entity Data Model, it contains a navigation property that provides access to the related entity. It's important to understand, though, that related objects aren't automatically loaded into the object context when a query is executed. Rather, they're loaded when they're referred to in code. This is called lazy loading.

For example, when the query in the fourth example in figure 18-4 is used to load a Product object into the object context, the related Category object isn't loaded. Then, when the Category navigation property of the Product object is used to get the value of the LongName property of the category, as shown in the fifth example, a second query is executed to retrieve the Category object. That way, the Category object is only retrieved when it's needed.

You can also use a process called eager loading to load the objects that are related to another object when a query is executed. To do that, you use the Include method as shown in the last example in this figure. Here, the Include method is used to load the Category object at the same time as the Product object. Then, when the Category navigation property of the Product object is used to get the value of the LongName property of the category, no second database query is needed because the Category object has already been loaded.