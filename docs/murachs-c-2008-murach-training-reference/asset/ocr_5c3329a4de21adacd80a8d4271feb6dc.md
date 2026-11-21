# # An introduction to classes

The topics that follow introduce you to the concepts you need before you create your own classes. First, you'll learn how classes are typically used in a business application to simplify the overall design of the application. Next, you'll learn about the variety of members you can add to a class. Then, you'll see a complete example of a simple class. Finally, you'll learn how classes are instantiated to create objects.

# ## How classes can be used to structure an application

Figure 12-1 shows how you can use classes to simplify the design of a business application using a multi-layered architecture. In a multi-layered application, the classes that perform different functions of the application are separated into two or more layers.

A three-layered application architecture like the one shown in this figure consists of a presentation layer, a middle layer, and a database layer. In practice, the middle layer is sometimes omitted and its functions split between the database and presentation layers. On the other hand, the design of some applications further develops the middle layer into additional layers.

The classes in the presentation layer handle the details of the application's user interface. For a Windows application, this consists of the form classes that display the user interface. One class is required for each form displayed by the application.

The classes of the database layer are responsible for all data access required by the application. These classes typically include methods that connect to the database and retrieve, insert, add, and delete information from the database. Then, the other layers can call these methods to access the database, leaving the details of database access to the database classes. Although we refer to this layer as the database layer, it can also contain classes that work with data that's stored in files.

The middle layer provides an interface between the database layer and the presentation layer. This layer often includes classes that correspond to business entities (for example, products and customers). It may also include classes that implement business rules, such as discount or credit policies. When the classes represent business objects, they are often called business classes.

One advantage of developing applications with a layered architecture is that it allows application development to be spread among members of a development team. For example, one group of developers might work on the database layer, another group on the middle layer, and still another group on the presentation layer.

Another advantage is that it allows classes to be shared among applications. In particular, the classes that make up the database and middle layers can be