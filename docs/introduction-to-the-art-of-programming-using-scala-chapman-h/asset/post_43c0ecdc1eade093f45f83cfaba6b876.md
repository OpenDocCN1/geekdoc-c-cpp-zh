
```
def +(v:Vect3D) = Vect3D(x+v.x, y+v.y, z+v.z)
def -(v:Vect3D) = Vect3D(x-v.x, y-v.y, z-v.z)
def *(c:Double) = Vect3D(c*x, c*y, c*z)
def /(c:Double) = Vect3D(x/c, y/c, z/c)
def dot(v:Vect3D) = x*v.x + y*v.y + z*v.z
def cross(v:Vect3D) = Vect3D(y*v.z-z*v.y, z*v.x-x*v.z, x*v.y-y*v.x)
}
```

```
object Vect3D {
def apply(x:Double, y:Double, z:Double) = {
new Vect3D(x,y,z)
}
}
```

This class defines a class to represent vectors in 3-space with some appropriate operations. Most of the things that you would want to do are present here. There is one thing that is missing though. If v is a Vect3D, you can do v*3 to scale the components of the vector up by 3. However, you can not do 3*v. To see why, remember that v*3 is seen in Scala as v.*(3). It is calling the * method on the v instance of the Vect3D class. That works because such a method has been defined. On the other hand, 3*v is trying to call a *(Vect3D) method on a number. That method was not part of the standard libraries so it does not work.

The solution to this is an implicit conversion. While Double does not have the needed * method, we can convert the Double to some other type that does. To make this work, we can add the following code to the companion object.

```
implicit def doubleToScaling(c:Double):VectScaler = new VectScaler(c)
```

```
class VectScaler(c:Double) {
def *(v:Vect3D):Vect3D = Vect3D(c*v.x, c*v.y, c*v.z)
}
```

The first line of this is the implicit conversion from Double to the type VectScaler. Below that is the definition of VectScaler. It is a simple class that contains only the method that we need here for multiplication against a Vect3D. To use this, you need to import that method into the local scope. This can be done with import Vect3D...

You should notice that what this did was to basically add a new method to the Double class. The ability to make it appear that a type has methods that was not originally part of it has been called "pimping an interface" because you are adding new features to provide functionality that is more to your liking.

## B.3.2 Rules and Limits on implicits

While implicit conversions bring a lot of power, they can make code harder to read and understand if they are abused. To help prevent this, Scala has rather strict rules on when implicit conversions will be invoked. First, they must be in scope. If calling the conversion function would require any specifiers before the name, it will not be used as an implicit in that part of the code. Second, implicit conversions are not nested. If it would require two conversions to get from the declared type to a type that will work, Scala will not do that. Similarly, if there is ambiguity where two different implicit conversions could make the call work, neither will be used and you will get an error.

These various rules and limitations combine to make Scala implicits safer. They should not be invoked in ways that you are not expecting or would find overly confusing. What is more, Integrated Development Environment (IDE) plug-ins have the ability to show you what implicit conversions are being used at different points in your code so that it is even more clear.

## B.3.3 implicit Parameters

It is possible to get Scala to implicitly pass extra parameters into a method as well. This can be done for multiple reasons, including passing implicit type conversions. Scala will only implicitly include the last argument list to a method or function. Typically, methods that have implicit parameters are curried. For the last parameter to be supplied implicitly the argument list must be labeled as implicit and there must be a value matching each of the types in that parameter list which is in scope and labeled as implicit. Note that this implies that you can make implicit val declarations as well as implicit def declarations.

If you look in the Application Programming Interface (API), for example at scala.collection.Seq, you will see many examples of methods that include implicit parameters. In the collections library the implicit parameter list is almost always a single parameter of type CanBuildFrom.

## B.3.4 The Meaning of <%

When you put <% as a bound on a type parameter, Scala switches it to a normal type bound and adds a curried implicit parameter to the method. That extra parameter will be filled in with an appropriate implicit conversion from the current scope if one is available.

## B.4 sealed classes

Many functional languages have a construct called algebraic types. This allows you to say that a type can be represented by a small number of different possible structures/values. If all you want are separate values, the Enumeration described above is the way to go. When the different possibilities have different structure to them, the normal object-oriented way to represent that is with inheritance. The one shortcoming of inheritance in this case is that anyone can add other subtypes at a later date, and that might be a problem. If you make a class final, no subtypes are allowed. In this case you want to be able to limit the subtypes to a specific number.

This mechanism is provided in Scala with the sealed keyword. A sealed class can be extended, but all the subtypes have to appear in the same file as the original declaration. That gives you much stronger control over what subtypes exist.

There is another benefit to a class being sealed in the form of error checking for match expressions. If you do a match on an expression whose type is a sealed class, Scala will produce syntax errors if you do not have cases that can match all subtypes. This completeness checking makes it so that you should not get MatchExceptions when a type comes in that you were not expecting.

The standard usage of a sealed class is to use a sealed abstract class that is completely empty at the top of the hierarchy, then have various case classes or case objects which extend the first class. The use of case types makes it easier to take full advantage of the pattern matching.

## B.5 Covariant, Contravariant, and Invariant Types

Chapter 25 brought up the concept of covariant types in relation to immutable linked lists. This deals with how Scala treats type parameters when it comes to determining subtype relationships for the main type. Imagine you have the following declarations.

```
class Stuff[A](val a:A)
class MoreStuff[A](a:A, val b:A) extends Stuff[A](a)
```

You can see from this that MoreStuff is a subtype of Stuff. However, this ignores the fact that Stuff and MoreStuff are not well-defined types on their own. In reality, you have to provide a type parameter to have a well defined type. In this case we can say that MoreStuff[String] is a subtype of Stuff[String]. The question is, is MoreStuff[String] and subtype of Stuff[AnyRef]? You might be tempted to say that it is, but as written, it is not. If you try to pass an instance of MoreStuff[String] into a function/method that accepts Stuff[AnyRef], Scala will complain. If you put the types above into the REPL, you can quickly test that with the following.

```
scala> def hasNull(s:Stuff[AnyRef]) = s.a==null
hasNull: (s: Stuff[AnyRef])Boolean
```

```
scala> val s = new Stuff("Hi!")
s: Stuff[String] = Stuff@c8d310f
```

```
scala> hasNull(s)
<console>:11: error: type mismatch;
 found : Stuff[String]
 required: Stuff[AnyRef]
Note: String <: AnyRef, but class Stuff is invariant in type A.
You may wish to define A as +A instead. (SLS 4.5)
hasNull(s)
       ^
```

```
scala> val ms = new MoreStuff("hi","mom")
ms: MoreStuff[String] = MoreStuff@f35e20aca
```

```
scala> hasNull(ms)
<console>:12: error: type mismatch;
 found : MoreStuff[String]
 required: Stuff[AnyRef]
Note: String <: AnyRef, but class Stuff is invariant in type A.
You may wish to define A as +A instead. (SLS 4.5)
hasNull(ms)
       ^
```

This happens because the default behavior is for type parameters to be invariant. That means that types with different type parameters are always unrelated, regardless of the inheritance relationships between the main types or the type parameters.

The type MoreStuff does not even have to be involved. You might expect that Stuff[String] should be a subtype of Stuff[AnyRef]. However, if A is invariant that is not the case either, as shown here.

```
scala> val s = new Stuff("Hi")
s: Stuff[String] = Stuff@c8d310f
```

```
scala> hasNull(s)
<console>:11: error: type mismatch;
 found   : Stuff[String]
 required: Stuff[AnyRef]
Note: String <: AnyRef, but class Stuff is invariant in type A.
You may wish to define A as +A instead. (SLS 4.5)
  hasNull(s)
```

As the error message above indicates, this could be fixed by using the type parameter +A instead of just A. That makes the type parameter covariant. When the type parameter is covariant, the full types will be subtypes if the parameters are subtypes and the main types are the same or subtypes. In this particular example just adding a + will make this work.

```
class Stuff[+A](val a:A)
```

With this one character, everything else from above will work.

So you might wonder why invariance is the default instead of covariance. To make that clear, consider the following change to Stuff and a function that works on it.

```
class Stuff[A](var a:A)
def changeStuff(s:Stuff[AnyRef]) = s.a = List(1,2,3)
```

Now that the a member is a var, things are a bit different. Consider what happens if Scala let you pass in an instance of Stuff[String]. In that object, a has to be a String. This function would try to assign to it a List[Int], an operation that should clearly fail. The switch to a var makes covariance for this class unsafe. Scala can even tell you that.

```
class Stuff[+A](var a:A)
<console>:7: error: covariant type A occurs in contravariant position in type A of
value a
class Stuff[+A](var a:A)
          ^
```

As the error message indicates, it is the assignment method into the var that is really causing the problem. This also shows that Scala can tell if it is safe for a type to be covariant or contravariant. It is always safe to be invariant. That's why invariant is the default. The algorithm that Scala uses to determine what is safe is beyond the scope of this appendix, but a good rule of thumb is that when the type is passed into a method, that is a contravariant position. When they are returned from methods, that is a covariant position. For a type parameter to be either covariant or contravariant, it can not occur in a position of the other end. Since a public var implicitly makes one of each, any type of a public var has to be invariant.
