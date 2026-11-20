You should replace the comment with the CBox class definition from Ex8_06.cpp. You need not worry about the `operator>()` function that supports comparison of a CBox object with a value of type `double`, as this example does not need it. With the exception of the default constructor, all the member functions of the template are defined by separate function templates, just to show you a complete example of how it's done.

In `main()`, you create an array of three `CBox` objects and then use this array to initialize a `CSamples` object that can store `CBox` objects. The declaration of the `CSamples` object is basically the same as it would be for an ordinary class, but with the addition of the type parameter in angled brackets following the template class name.

The program will generate the following output:

The biggest box has a volume of 120

Note that when you create an instance of a class template, it does not follow that instances of the function templates for function members will also be created. The compiler will only create instances of templates for member functions that you actually call in your program. In fact, your function templates can even contain coding errors and, as long as you don't call the member function that the template generates, the compiler will not complain. You can test this out with the example. Try introducing a few errors into the template for the `Add()` member. The program will still compile and run because it doesn't call the `Add()` function.

You could try modifying the example and perhaps seeing what happens when you instantiate classes by using the template with various other types.

> **NOTE** You might be surprised at what happens if you add some output statements to the class constructors. The constructor for the `CBox` is being called 103 times! Look at what is happening in the `main()` function. First, you create an array of three `CBox` objects, so that's three calls. You then create a `CSamples` object to hold them, but a `CSamples` object contains an array of 100 variables of type `CBox`, so you call the default constructor another 100 times, once for each element in the array. Of course, the `maxBox` object will be created by the default copy constructor that is supplied by the compiler.

# Class Templates with Multiple Parameters

Using multiple type parameters in a class template is a straightforward extension of the example using a single parameter that you have just seen. You can use each of the type parameters wherever you want in the template definition. For example, you could define a class template with two type parameters:

```
template<class T1, class T2>
class CExampleClass
{
```