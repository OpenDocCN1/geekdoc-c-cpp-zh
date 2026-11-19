A simple example of this would be the following code which will read all the integer values from any source that has the methods hasNextInt and nextInt.

```
```scala
def structRead[A <: { def hasNextInt():Boolean; def nextInt():Int }
}](source:A):mutable.Buffer[Int] = {
val buf = mutable.Buffer[Int]()
while(source.hasNextInt) buf += source.nextInt
buf
}
```
```

An example of such a type is java.util.Scanner. The use of a structural type makes it so that this code will work with any type that has those two methods, regardless of what it inherits from.

It is worth noting that you can not normally use structural types with sorts. The reason that structural types can not be recursive the way normal type bounds can. So you can not use a structural type to say that you want a type which can be compared to itself.

# 19.5 End of Chapter Material

# 19.5.1 Summary of Concepts

+   • Polymorphic code is code that can work with many types. Universal polymorphism implies that it can work with an infinite number of types.

+   • Inclusion polymorphism is a form of universal polymorphism that comes from sub-typing. Scala, like most class based object-oriented languages, gets this through inheritance.

+   – Subtypes can not get direct access to private members of the supertype. The protected visibility is meant to address this, but it is not as secure as private because you have little control over what code might inherit from any class you write.

+   – The super keyword refers to the part of the current object that holds the supertype and can be used to make calls on methods in the supertype that have been overridden in the current class.

+   – Anonymous classes are created when a call to new on a type is followed by a block of code. This was done earlier in the book to make Panels and Frames without explicitly stating that is what we were doing.

+   – Members and methods of a class can be left undefined. Such members are called abstract. If you have abstract members in a class the class itself must be declared abstract. You can not instantiate abstract classes.

+   – A class can only inherit from one other class. There is a similar construct called a trait that allows for multiple inheritance. A trait is much like an abstract class.