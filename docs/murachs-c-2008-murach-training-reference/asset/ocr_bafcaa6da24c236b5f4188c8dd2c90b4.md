# Business classes for a Product Maintenance application

![](bbox=[0.156, 0.121, 0.812, 0.686])

# Description

+   - You can use inheritance in your applications to create generic base classes that implement common elements of related derived classes. For example, if you need separate classes to represent distinct types of products, you can create a Product base class and then use it to create a separate derived class for each type of product.
+   - It's also common to create classes that inherit from classes that are defined by the .NET Framework. For example, you might create a ProductList class that inherits the List<Product^> class.
+   - When you inherit a class, you can use the derived class whenever an instance of the base class is called for. For example, a ProductList object that's based on a class that inherits List<Product^> can be used whenever a List<Product^> object is called for.