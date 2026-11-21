
### Code that creates a reference to another array

```
array<double>^ inches1 = gcnew array<double>(3) {1,2,3};
array<double>^ inches2 = inches1;
inches2[2] = 4; // changes the third element
```

### Code that reuses an array variable

```
inches1 = gcnew array<double>(20); // make a new array with 20 elements
```

### How to copy elements of one array to another array

### The syntax for copying elements of an array

```
Array::Copy(fromArray, toArray, length);
```

### Another way to copy elements from one array to another

```
Array::Copy(fromArray, fromIndex, toArray, toIndex, length);
```

### Code that copies all the elements of an array

```
array<double>^ inches = gcnew array<double>(3) {1,2,3};
array<double>^ centimeters = gcnew array<double>(3);
Array::Copy(inches, centimeters, inches->Length);
for (int i = 0; i < centimeters->Length; i++)
    centimeters[i] *= 2.54; // set the new values for this array
```

### Code that copies some of the elements of an array

```
array<String^>^ names = {"Vasquez", "Murach", "Boehm"};
array<String^>^ lastTwoNames = gcnew array<String^>(2);
Array::Copy(names, 1, lastTwoNames, 0, 2);
```

### Description

- An array is a reference type, which means that an array variable contains a reference to an array object. To create another reference to an existing array, you assign the array to another array variable. Then, both array variables point to the same array in memory.
- To reuse an array variable so it refers to an array with a larger or smaller number of elements, you create a new array and assign it to that variable. When you do, the original array is discarded unless another array variable refers to it.
- To copy the elements of one array to another array, you use the Copy method of the Array class.
- To copy a specified number of elements from an array beginning with the first element, you can use the first syntax shown above. Then, you use the length argument to specify the number of elements to copy.
- To specify the first element in an array that you want to copy, you use the second syntax shown above. Then, the fromIndex argument specifies the index of the first element that's copied, the toIndex argument specifies the index where the first element is copied to, and the length argument specifies the number of elements that are copied.
- When you copy an array, the target array must be the same type as the sending array and it must be large enough to receive all of the elements that are copied to it.

## How to code methods that work with arrays

Figure 8-11 presents the techniques you can use to code methods that return and accept arrays. To return an array from a method, you specify an array as the return type as shown in the first example. Then, you define an array within the code for the method and use the return statement to return that array.

To call a method that returns an array, you use the same techniques that you use for calling any other method. In this figure, the statement that calls the GetRateArray method declares an array variable and assigns the return value of the method to this variable. In this case, the method requires an argument that supplies the number of elements that the array should contain.

The second example shows how to code a method that accepts an array as an argument. To do that, you define the parameter as an array. Then, within the method, you can use all the techniques that you've learned for working with arrays to work with this parameter. In this case, a method named ToCentimeters is used to convert the inch measurements in an array to centimeters.

To call a method that's defined with an array parameter, you just pass an array argument as shown here. Note, however, that unlike other arguments, arrays are automatically passed by reference. As a result, any changes that you make to the values stored in the array parameter will be reflected in any array variables in the calling method that refer to the array. In this figure, for example, the values in the measurements array are updated after the ToCentimeters method is called.

### How to return an array from a method

The code for a method that returns an array

```
private: array<double>^ GetRateArray(int elementCount)
{
    array<double>^ rates = gcnew array<double>(elementCount);
    for (int i = 0; i < rates->Length; i++)
        rates[i] = (double) (i + 1) / 100;
    return rates;
}
```

A statement that calls the method

```
array<double>^ rates = this->GetRateArray(4);
```

### How to code a method that accepts an array argument

A method that converts inches to centimeters

```
private: void ToCentimeters (array<double>^ measurements)
{
    for (int i = 0; i < measurements->Length; i++)
        measurements[i] *= 2.54;
}
```

Statements that declare the array and call the method

```
array<double>^ measurements = {1,2,3};
this->ToCentimeters(measurements);
```

### Description

- To return an array from a method, you code the array keyword, followed by the type of elements it contains in angle brackets and a hat symbol for the return type.
- To accept an array as a parameter of a method, you code the array keyword, followed by the type of elements it contains in angle brackets and a hat symbol for the parameter type. By default, arrays are passed by reference.

## How to work with collections

Like an array, a *collection* can hold one or more elements. Unlike arrays, collections don't have a fixed size. Instead, the size of a collection is increased automatically when elements are added to it. In addition, most types of collections provide methods you can use to change the capacity of a collection. In other words, collections are *mutable*. As a result, collections are usually more appropriate and can usually manage system resources better than arrays when you need to work with a varying number of elements.

In the topics that follow, you'll learn how to use four types of collections: lists, sorted lists, queues, and stacks. Although the .NET Framework provides for other collections, these are the ones you'll use most often.

## Commonly used collection classes

Prior to .NET 2.0, the collection classes in the .NET Framework could store any type of object. As a result, the collections created from these classes are sometimes referred to as *untyped collections*. In fact, you can store different types of objects in the same collection, even though that's usually not a good idea. However, if you accidentally write code that adds the wrong type of object to an untyped collection, it will result in an error that won't be discovered until you run the application.

That's why the collection classes in the .NET 2.0 Framework use a feature known as *generics* to allow you to create *typed collections*. With a typed collection, you specify the data type in angle brackets (<>) after the name of the collection class. Then, you can only store objects of the specified data type in that collection, and any errors will be discovered when you attempt to compile the application.

Figure 8-12 shows four of the most commonly used typed collections that were introduced with .NET 2.0. The classes for these collections are stored in the System.Collections.Generic namespace.

In addition, this figure shows the four corresponding untyped collections that are commonly used prior to .NET 2.0. The classes for these collections are stored in the System.Collections namespace and are included in the .NET 2.0 Framework. As a result, they're still available to C++ 2008 applications. (Remember that the .NET 2.0 Framework is a subset of the .NET 3.0 Framework, and the .NET 3.0 Framework is a subset of the .NET 3.5 Framework. So these collections are available when you use the .NET 3.0 or 3.5 Framework as well.)

As you'll see in the next figure, typed collections have several advantages over untyped collections. As a result, you'll typically want to use typed collections for most new development. However, you may need to use untyped collections when working with legacy applications.
