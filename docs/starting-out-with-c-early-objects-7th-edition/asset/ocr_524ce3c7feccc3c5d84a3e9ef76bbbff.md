double, long, string, or any other type that you can define. The rule is that you form the name of such an actual class by appending a list of the types enclosed in angle brackets (<>) to the name of the class template.

+   * SimpleVectorDouble<>: is the name of a class that stores arrays of double.
+   * SimpleVectorChar<>: is the name of a class that stores arrays of string.
+   * SimpleVectorChar<>: is the name of a class that stores arrays of char.

Let us look at some examples of defining objects:

```
SimpleVectorDouble dblVect;
SimpleVectorChar<char> charVect;
SimpleVectorDouble dblVect2(10);
```

The first two statements use default constructors to create an array of dblVect and charVect respectively arrays of int and double of size 0. The last statement uses the default constructor to create an array of 10 elements of type double.

Defining member functions of a template class inside the class is straightforward: an example is furnished by the definition of the default constructor in the SimpleVector class. To define a member function outside the class, you must prefix the definition of the member function with a template header that specifies the template parameter. In addition to the definition, you use the name of the class template followed by a list of the type parameters enclosed in angle brackets whenever you need the name of the class.

Let us use the operator [] function to illustrate the definition of a member function outside the class.

```
template class T
T SimpleVector<T>::operator[](int sub)
{
 if (sub < 0 || sub >= maxsize)
   error("subscript out of range");
 return aptr[sub];
}
```

In this definition, the name of the class is needed just before the scope resolution