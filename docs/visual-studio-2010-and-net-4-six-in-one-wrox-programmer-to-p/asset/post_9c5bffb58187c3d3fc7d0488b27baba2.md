
strings.Add("World")
For Each item In objects
Console.WriteLine(item)
Next
End Sub
End Module

When you build it, the compiler does not show up any warning or error. However, when you set Option Strict On, the compiler gives an error message for the objects declaration telling you that there is no implicit conversion from an IList(Of String) to an IList(Of Object).

The main reason is that the following kinds or relationships between types are often confused:

- Inheritance — A type descending from another type.
- Realization — A type implements an interface.
- Generic parameter substitution — A generic type's type parameters are substituted with concrete (closed) types.

Although List(Of String) realizes IList(Of String) (that is, a closed form of IList(Of T)) just as List(Of Object) realizes IList(Of Object) (that is, a closed form of IList(Of T)), it does not mean that IList(Of String) is assignable to an IList(Of Object). Figure 22-3 shows a relationship diagram to help explain why this is so.

![](img/82380937858cf194794c233587bd3c1e_1068_0.png)

### FIGURE 22-3: List(Of T) relationship diagram

The solid lines represent inheritance, dashed lines mark realization, and double lines stand for parameter substitution. It is obvious from the figure that the most common ancestor of these types is System.Object. While traversing through inheritance and realization in linear inheritance (like son, father, and grandfather in a family), parameter substitution means collateral relation (such as a second cousin in a family).

IList(Of String) and IList(Of Object) are in collateral relation. Often, at first sight, developers assume this is linear inheritance just because they share the same generic type as a kind of ancestor. So, there is a false expectation that IList(Of String) is assignable with a variable of IList(Of Object).

It is not just an unnecessarily strict check of the compiler. The discussed assignment can even lead to hurting type safety. Look at the following code:

```
Module Module1

    Public strings As IList(Of String) = New List(Of String) From
        ("Zero", "One", "Two", "Three", "Four")
    Public objects As IList(Of Object) = strings

    Sub Main()
        objects(3) = 3
        Dim three As String = strings(3)
    End Sub
End Module
```

If the objects = strings assignment were allowed, in the objects(3) = 3 assignment, an Integer was about to be inserted into a list of Strings and subsequently extracted as a String. This would be a type-safety violation, so that is why the assignment is invalid, resulting in compilation error.

Note that the whole situation is about how you can substitute instances of types with instances of other types. It is natural for OOP developers to think that substitutions are allowed by linear inheritance, but there are also other cases where theoretically collateral (and other types of) substitutions can be done.

The following code mirrors such a situation:

```
Public strings As IList(Of String) = New List(Of String)
Public objects As IEnumerable(Of Object) = strings
```

Note that IEnumerable(Of T) has a single method with the signature of the following:

```
GetEnumerator() As IEnumerator(Of T)
```

Thus, there is no way you can make such an assignment as this in the previous code, so you have no opportunity to put the wrong type of things into strings through objects, because objects doesn't have any method that takes an element into:

```
objects(3) = 3
```

So, here the assignment that hypothetically could work without issues:

```
Public objects As IEnumerable(Of Object) = strings
```

If you can enumerate through instances of System.Object and use the elements in the enumeration for some operations over System.Object, those operations should work, even if you enumerate through instances of System.String. Why? Because System.String is assignable to a System.Object, so you can pass a System.String parameter to an operation (method) expecting System.Object.

The surprising fact is that this code compiles and works in Visual Basic 2010 with `Option Strict On`, although it does not compile with Visual Basic 2008.

This kind of substitution is called *covariance*. In programming languages, covariance provides the capability to use a more derived type than that originally specified. There is a pair of covariance, *contravariance*, that provides the capability to use a less derived type.

> Understanding the basics of variance will help you in becoming a more productive developer. Read the “Bird’s-Eye View of Variance” section in Chapter 24 to learn more about the concepts behind variance.

## Variance in Visual Basic 2010

Right now, C# implements only a subset of behavior that theoretically could be achieved by covariance and contravariance. However, the result the CLR designers achieved with this new version are significant and really practical. Both Visual Basic 2010 and C# 4.0 have all features to utilize variance in CLR. The current Visual Basic 2010 variance implementation can be characterized with the following points:

- For non-generic types, nothing has been changed from the previous version of Visual Basic by means of variance.
- The way of providing variance for generic types is marking type parameters of a generic type as *variant*. Because of a restriction in the CLR, variant type parameters can be declared only on generic interface and delegate types.
- Variance only applies when there is a reference conversion between type arguments. For example, variance applies for `IEnumerable(Of String)` and `IEnumerable(Of Object)` because there is a reference conversion between `String` and `Object`. However, the conversion from `Integer` to `Object` is a boxing conversion, and so variance does not apply for `IEnumerable(Of Integer)` and `IEnumerable(Of Object)`.
- Variance is not automatic. The compiler will not infer whether a type parameter is covariant or contravariant. Developers must explicitly declare their intentions.

> When `Option Strict Off` is used, Visual Basic allows any implicit conversion and does not raise any compilation error. When you intentionally use variance, it is highly recommended that you use `Option Strict On` to observe type cast and conversion issues during compile time.

### Covariance

Following is an example of *covariance*:

```
Public strings As IList(Of String) = New List(Of String)
Public objects As IEnumerable(Of Object) = strings
```

Although this does not compile with Visual Studio 2008 when Option Strict is on, it works in Visual Basic 2010. The compiler accepts it, and generates proper code for executing the previous declarations. The key for this behavior is that `IEnumerable(Of T)` and `IEnumerator(Of T)` interfaces are declared with a variant type parameter `T`:

```
Public Interface IEnumerable(Of Out T)
    Inherits IEnumerable

    Function GetEnumerator() As IEnumerator(Of T)
End Interface

Public Interface IEnumerator(Of Out T)
    Inherits IDisposable, IEnumerator
    ReadOnly Property Current As T
End Interface
```

The only change in the syntax of interface definitions — related to the previous language versions — is the `Out` modifier in the previous declarations. The `Out` modifier signifies that the `T` can only occur in an output position in the interface — otherwise, the compiler will raise an error. This restriction provides (of course, it can be proven) that the interface becomes covariant in *T*, which means that an `IEnumerable(Of X)` is considered an `IEnumerable(Of Y)` if it has a reference conversion to `Y`.

Because of this definition, a sequence of strings can substitute a sequence of objects, and the previous code works. This covariant behavior is very useful in correlation with LINQ query expressions.

To experiment with this, create a console application and name it *CovarianceSample*. Add a new code file named `Pet.vb` to the project and paste the code in Listing 22-6 into this new file.

### LISTING 22-6: Pet.vb

```
Public MustInherit Class Pet
    Public Property NickName As String
    Public Property Age As Integer

    Public Shared Function ShackUpWith( _
        ByVal atHome As IEnumerable(Of Pet), _
        ByVal newComers As IEnumerable(Of Pet)) As IEnumerable(Of Pet)

        Return atHome.Union(newComers)
    End Function

End Class
```
