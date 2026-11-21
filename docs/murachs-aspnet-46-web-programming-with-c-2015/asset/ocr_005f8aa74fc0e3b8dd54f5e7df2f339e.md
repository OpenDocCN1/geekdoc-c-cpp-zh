# How to code a service contract class that implements the interface

Once you have a service contract interface in place, you write the service contract class that implements the interface's properties, methods, and events. Figure 24-4 presents the CategoryService.svc.cs file, which is the service contract class that implements the ICategoryService interface.

This CategoryService class starts by declaring a private CategoryDB object named data, which is initialized in the class's constructor. This is the data access class that will be used to interact with the database, and it is like the data access class that provides the methods for the object data source in chapter 17. The rest of the methods in the class implement the methods defined by the interface.

As the interface in the last figure specifies, the GetCategories method in the service contract class returns a list of Category objects. Similarly, the GetCategoryById method in the contract class returns one Category object based on the category ID that's passed to the method as a string.

In contrast, the InsertCategory, UpdateCategory, and DeleteCategory methods all return int types. This is because the data access class methods return the number of rows affected by the operation. By returning this value, these methods provide the clients that call these methods with a way of checking the results of the insert, update, and delete operations.

In some cases, you will also want to return information to the client if an error occurs. An easy way to do that is to return a specific value if the operation fails. In this figure, you can see that the InsertCategory method returns a value of -1 if the InsertCategory method of the data access class throws an exception. Although this has the benefit of being simple, the drawback is that the client will need to know what the return value means.

Another way to return error information to the client is through the use of fault contracts. To learn more, you can refer to the MSDN documentation.