and return their elements as object types—that is, the element type of a collection class is an object. To understand the implications of this, it is helpful to contrast an array of int variables (int is a value type) with an array of objects (object is a reference type). Because int is a value type, an array of int variables holds its int values directly, as shown in the following image:

![](bbox=[0.183, 0.175, 0.52, 0.345])

Now consider the effect when the array is an array of objects. You can still add integer values to this array. (In fact, you can add values of any type to it.) When you add an integer value, it is automatically boxed, and the array element (an object reference) refers to the boxed copy of the integer value. Similarly, when you remove a value from an array of objects, you must unbox it by using a cast. (For a refresher on boxing, refer to Chapter 8.) The following picture shows an object array populated with integer values:

![](bbox=[0.183, 0.495, 0.52, 0.755])

The following sections provide a very quick overview of four of the most useful collection classes. Refer to the Microsoft .NET Framework Class Library documentation for more details on each class.

> Note. There are other collection classes that don't always use object as their element type and that can hold value types as well as references, but you need to know a bit more about C# before learning about them. You will meet these collection classes in Chapter 18, 'Introducing Generics.'