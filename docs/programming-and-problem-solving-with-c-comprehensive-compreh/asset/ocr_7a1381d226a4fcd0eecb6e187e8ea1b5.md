statements would declare them: GList<float> listOfFloats; GList<string> listOfStrings;

Although using templates allows us to create generic data types, as noted in the comments, our implementation of the GList operations requires the items on the list to be comparable using the relational operators. Thus we cannot define GList<Name> listOfNames;

because class Name uses function ComparedTo rather than the relational operators. It is important to document any restrictions on the types that can be used to instantiate a generic class. In a later section, we discuss ways to redefine the relational operators so that they can be applied to a class such as Name.

Another aspect of our GList type that's not fully generic is that its size is fixed to 100 components. It would be useful if the client code could specify a value for MAX_LENGTH when instantiating GList. C++ provides another mechanism to enable this behavior.

In addition to listing type names in the template parameter list, C++ permits us to include non-type parameters there as well. We can use these parameters to initialize the specialization. Non-type template parameters are restricted to just a few types: ints, enums, pointers, and references. In this book, we look only at the use of int non-type template parameters. Another restriction is that the value of an argument to such a parameter must be fixed at compile time. Thus, for example, we can't instantiate a template using an argument value that is input by the user at run time.

Here is how we can enable instantiation of any size of GList. In the template declaration and in each of the function templates, we change the heading to include an int parameter called MAX_LENGTH, as highlighted here: template<class ItemType, const int MAX_LENGTH>

Here we have made the parameter a constant, and written the identifier in the style of a constant. We're not required to use const, but in this case we want to ensure that MAX_LENGTH is not allowed to change. In the temperatures program, we then change the instantiation of the GList class to the following: GList<int, 100> temps; // List of temperature readings

The result is identical to that produced by the earlier code. But now, if we discover that we are running out of space in the list, we can just change the instantiation in the client code as follows, rather than having to edit the declaration of GList<int, 275> temps; // List of temperature readings GList:

You are asked in the exercises to make these changes to the code and test them.