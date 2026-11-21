# The architecture of a three-layered application

![](bbox=[0.126, 0.11, 0.75, 0.53])

# Description

+   - To simplify development and maintenance, many applications use a *three-layered architecture* to separate the application’s user interface, business rules, and database processing. Classes are used to implement the functions performed at each layer of the architecture.
+   - The classes in the *presentation layer* control the application’s user interface. For a Windows Forms application, the user interface consists of the various forms that make up the application.
+   - The classes in the *database layer* handle all of the application’s data processing.
+   - The classes in the *middle layer*, sometimes called the *business rules layer*, act as an interface between the classes in the presentation and database layers. These classes can represent business entities, such as customers or products, or they can implement business rules, such as discount or credit policies.
+   - When the classes in the middle layer represent business entities, the classes can be referred to as *business classes*, and the objects that are created from these classes can be referred to as *business objects*.
+   - Often, the classes that make up the database layer and the middle layer are implemented in *class libraries* that can be shared among applications.

Figure 12-1 How classes can be used to structure an application