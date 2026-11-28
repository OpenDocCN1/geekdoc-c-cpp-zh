# # Dynamic Objects

+   - Dynamic type checking happens at run-time, not compile time.
+   - The dynamic type tells the compiler to do dynamic type checking for the variable.
+   - Dynamic objects allow you to add and remove members at run-time.
+   - IDynamicMetaObjectProvider tells the dynamic language runtime how to look up members dynamically.
+   - ExpandoObject allows for simple, growable dynamic objects.
+   - Deriving from DynamicObject allows for greater control over dynamic members.

Types are a big deal in C#. We spend a lot of time defining what a new class or struct will look like. We worry about getting inheritance hierarchies right. We carefully cast to and from types, and make sure that everything is of the type it ought to be when assigning variables and calling methods.

Throughout the bulk of the C# world, types are considered "static" at run-time. (Not to be confused with the static keyword.) That is, you define a class, add properties and methods, and work with the class in the rest of your code. But the type can't change while the program is executing. Methods can't be added while the program is running. New properties can't be defined on the fly. This puts C# in the category of statically typed languages. Or it could be said that the compiler does static type checking.

There are some advantages and disadvantages to this. The primary advantage is that the compiler can guarantee that everything you do is "safe." If you attempt to call a method on an object, the compiler makes sure that the method exists. Reading a value from a property will work, because you know it will be there. Any errors of this nature are caught when you try to compile your program.

On the other hand, having the flexibility to add new methods, properties, and other elements at run-time is a powerful proposition. This is called dynamic typing, and a number of languages (Python, Ruby, JavaScript, Lua, etc.) allow this on any object. To be clear, with dynamic typing, the system still makes sure that the member is there when used; it just does so at run-time instead of at compile time. This is called dynamic type checking.