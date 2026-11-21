# How the Entity Framework works

![](bbox=[0.152, 0.102, 0.786, 0.482])

# Three ways to query a conceptual model

| Technique | Description |
| :--- | :--- |
| LINQ to Entities | LINQ that's designed for working with a conceptual model. |
| Entity SQL | An independent dialect of SQL that can be used to work with entities. |
| Query builder methods | LINQ-style queries that use Entity SQL. |

# Description

+   * The Entity Framework provides a layer between the database used by an application and the objects used by an application. The purpose of this layer is to provide an interface that allows the data in the database to be presented to the application as objects.
+   * To provide the interface between objects and database, the Entity Framework uses an Entity Data Model that defines a conceptual model, a storage model, and mappings between the two models.
+   * The conceptual model defines the entities and relationships used by the application. The storage model defines the structure of the database that's being used by the application. And the mappings define how the conceptual and storage model are related.
+   * When you execute a query against a conceptual model, Object Services works with the EntityClient data provider and the Entity Data Model to translate the query into one that can be executed by the database. When the results are returned from the database, Object Services translates them back to the objects defined by the conceptual model.
+   * The Entity Framework also provides for tracking changes to the objects created from the conceptual model and for submitting those changes to the database.