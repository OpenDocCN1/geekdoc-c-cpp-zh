piled version of method printArray appears as shown in Fig. 20.4—there's only one copy of this code, which is used for all printArray calls in the example. This is quite different from similar mechanisms in other programming languages, such as C++'s templates, in which a separate copy of the source code is generated and compiled for every type passed as an argument to the method. As you'll see in Section 20.4, the translation and compilation of generics is a bit more involved than what we've discussed in this section.

By declaring printArray as a generic method in Fig. 20.3, we eliminated the need for the overloaded methods of Fig. 20.1 and created a reusable method that can output String representations of the elements in any array that contains objects. However, this particular example could have simply declared the printArray method as shown in Fig. 20.4, using an Object array as the parameter. This would have yielded the same results, because any Object can be output as a String. In a generic method, the benefits become more apparent when you place restrictions on the type parameters, as we demonstrate in the next section.

```
public static void printArray(Object[] inputArray) {
   // display array elements
   for (Object element : inputArray) {
      System.out.printf("%s ", element);
   }

   System.out.println();
}
```

Fig. 20.4 | Generic method printArray after the compiler performs erasure.

# 20.4 Additional Compile-Time Translation Issues: Methods That Use a Type Parameter as the Return Type

Let's consider a generic method in which type parameters are used in the return type and in the parameter list (Fig. 20.5). The application uses a generic method maximum to determine and return the largest of its three arguments of the same type. Unfortunately, the relational operator > cannot be used with reference types. However, it's possible to compare two objects of the same class if that class implements the generic interface Comparable<T> (from package java.lang). All the type-wrapper classes for primitive types implement this interface. Generic interfaces enable you to specify, with a single interface declaration, a set of related types. Comparable<T> objects have a compareTo method. For example, two Integer objects, integer1 and integer2, can be compared with the expression:

```
Integer.compareTo(1, 2)
```

When you declare a class that implements Comparable<T>, you must define method compareTo such that it compares the contents of two objects of that class and returns the comparison results. Method compareTo must return

+   - 0 if the objects are equal,
+   - a negative integer if object1 is less than object2 or
+   - a positive integer if object1 is greater than object2.