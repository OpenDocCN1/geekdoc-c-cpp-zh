# Two projects that use the Validator class

![](bbox=[0.15, 0.105, 0.585, 0.285])

# Two projects that access the Validator class via a class library

![](bbox=[0.15, 0.33, 0.69, 0.43])

# Description

+   - Class libraries provide a central location for storing classes that are used by two or more applications.
+   - When you store a class in a class library, you don’t have to include the class in each application that uses it. Instead, you include a reference to the class library in those applications.
+   - When you modify a class in a class library, the changes are immediately available to all applications that use the library.
+   - To create a class library, you develop a class library project. Then, when you build the project, Visual Studio creates a DLL file for the class library. It’s this DLL that you refer to from any application that needs to use the class library.