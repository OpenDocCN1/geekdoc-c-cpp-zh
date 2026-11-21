# Object types and casting

Now that you've learned the basics of inheritance and you've seen an example of an application that uses it, you're ready to learn some additional techniques that are often required when you work with inheritance. That includes casting objects and getting information about an object's type.

# How to use the Type class to get information about an object's type

As you know, the System::Object class includes a GetType method that you can use to get a Type object that represents the type of a .NET object. Figure 14-15 lists some of the members of the Type class that you can use to get information about an object. For example, you can use the Name property to get the name of a type, such as “Object” or “String,” you can use the Namespace property to get the name of the namespace that contains a type, such as “System:,” and you can use the FullName property to get the fully qualified name of a type, such as “System.String.” In addition, you can use the BaseType property to get a Type object that represents the type of the class that a type inherits.

The first example in this figure shows how you can use these properties to display information about an object. Here, the GetType method is used to get information about an Object object. Notice that even though the variable has a type of Object, the Type object that’s returned by the GetType method represents a String object since a string value is assigned to the object.

The second example shows how you can code an if statement to test an object’s type. Here, I simply called the Object object’s GetType method to get a Type object. Then, I compared the Name property of that object to a string to determine if the object is of type String.

The third example shows another way to test an object’s type. Here, I used the static GetType method of the Type class to get a Type object for the String class of the System namespace. Then, I compared this type object to the Type object that’s returned by the GetType method of the Object object. Note that when you use the GetType method of the Type class, you must supply the fully qualified name of the class you want to get a Type object for.

Although the examples in this figure show how to use the Type class with .NET classes, you can also use this class with classes that you develop. If you do that, though, you should know that when you add a class to a Windows Forms project, the class is not included in a namespace by default. Because of that, the Namespace property of the Type object for that class will return an empty string, and the FullName property will return just the name of the type.

As you’ll learn in chapter 16, though, you’ll typically store the classes you develop in a separate class library project. Then, you can specify the namespace you want to contain those classes. In that case, the Namespace property of a Type object for any class in the library will return the name of the namespace, and the FullName property will include the name of the namespace.