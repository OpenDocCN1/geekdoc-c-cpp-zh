
```
display packages only
scala hide focus
c Annotation
o AnyRef
c Application
c Array
c Cell
c ClassFileAnnotation
t cloneable
o Console
c CounterIterator
t deprecated
c Equals
c Enumeration
c Equals
c FallbackArrayBuilding
c Function
c Function1
c Function2
c Immutable
c line
c Left
c LowPriorityImplicits
c MatchError
c Math
c Mutable
c native
c noinline
c NotDefinedError
c NotNull
c Option
c PartialFunction
c Predef
c Product
c Product1
c Product2
c Proxy
c Responder
c Right
c serializable
c SerialVersionUID
c Some
c specialized
c StaticAnnotation
c Symbol
c Transient
c Tuple1
c Tuple2
```

FIGURE 16.1: This is part of the right panel that you see when you first enter the API. The little circles with the letters c, o, and t indicate whether it is a class, object, or trait.

- So far, we have been putting `import` statements at the top of the file. This is not required though, they can go anywhere. `import` follows normal scoping rules. So if you put the `import` at the top of the file then the names brought in by it are visible through the whole file. However, if you put it inside of curly braces, the names that are `import`ed will only be visible through the end of the current scope.

- As we have seen before, you can use an underscore as a wildcard to represent everything in a certain scope.

- If you do not want to `import` everything, but you do want to `import` several things, you can put multiple names inside of curly braces.

- Names of packages and `classes` in Scala are truly nested. So if you have imported all the contents of some package, and want to then `import` a subpackage, you can leave off the first part of the name for the subpackage. For example, after you do `import scala.swing._` you can do `import event._` instead of `import scala.swing.event._` For that matter, because `scala._` is `import`ed by default, you can leave off that of everything.

- So far we have used `import` to bring in the contents of packages. It can be used to bring a lot more into the current scope. You can import package names or the members of objects. Things like the members of objects should definitely be done in limited scopes.

- You can give a different name to things that you `import` using a rocket, `=>` inside of the curly braces. Put the name the thing normally goes by on the left side and the name you want on the right side. For example, if you need to use the `java.util.List` you probably do not want to hide the `List` in Scala. To get around this you could do `import java.util.{List => JUList}` so that the name `JUList` refers to the Java version. You can also hide a name by putting an underscore to the right of the rocket. So if you want to import all of the `java.util` package except the `List` you could do this: `import java.util.{List => _, }`.

- Due to the nesting of packages, there are times when a particular name could refer to more than one package. To remove ambiguity, that name `root.` can be used to refer to the base below all packages. So `import root.scala.io.Source` can be used to refer to the `Source` type even if there are conflicts with the names `io` or `Source`.

## 16.5 End of Chapter Material

### 16.5.1 Summary of Concepts

- Objects are constructs that combine data and the functionality that operates on that data.

- The standard way of making objects in Scala is to define a `class` and instantiate objects from it. You can think of a `class` as a blueprint for making objects.
  - A `def` declaration in a class defines a method. A `val` or `var` declaration defines member data.

- classes can take parameters. By default they are not members. Adding val or var in front of the name makes it member data.

- By default, constructs declared inside of a class are public and can be seen by any code. A big part of the power of object-orientation comes from the ability to hide things so that other code can not get to it. The private modifier makes it so no code outside of the class can see the declaration. There is also a protected modifier that makes declarations visible only to subtypes.

- A big part of the benefit of making things private is that it can be used to hide implementation details. This facilitates the separation of interface and implementation.

- To enhance the expressivity of the language, Scala allows a broader range of names than most languages and interprets some method names in special ways.

- In addition to the “standard” names that start with characters or underscores and then have characters, numbers, or underscores, Scala allows two other types of names. One of those names that include only operator characters. The other is a “normal” name followed by an underscore and one or more operator symbols. Operator syntax, dropping the dot and the parentheses works for any method with a single argument. Operator precedence is determined by the first character. Operators ending in : are right associative.

- Unary prefix operators can be declared with a method name of unary_ followed by symbols including +, -, ~, and !.

- Scala does not have a strong syntactic distinction between methods and members. You can mimic a property of the class by writing a method with no arguments or parentheses along with a special method for assignment. That method has the name of the property followed by =.

- Function call syntax is expanded out to calls to the apply method.

- Indexed assignment is expanded out to a call to update.

- You can have multiple methods with the same name as long as they have different arguments. This is called overloading.

- Scala also allows object declarations which create singleton objects. These can not take arguments and are not instantiated with new. A single instance just exists for using.

- Scripts are good for small programs, but larger programs are written and run as applications. The entry point to an application is defined by a main method in an object. Top-level declarations are split to different files. Code is compiled with scalac and run using scala.

- An object with the same name as a class can be declared in the same file and it becomes a companion object. Companions have access to private declarations.

- The case keyword on a case class effectively adds a bit of code to a class. It makes all parameters into val declarations. It also adds a copy method and code for pattern matching.

- You can do a lot of different things with import statements. They can go anywhere in the code, rename things or hide them.

## 16.5.2 Exercises

1. Code in the chapter develops an immutable vector class. For this exercise you should develop a mutable vector class. When you do this, keep the behavior of the existing methods the same. What makes it mutable is that you will also define +=, -=, *=, and /= methods that mutate the vector on which they are invoked.

2. You can turn any script that you wrote previously into an application by embedding everything into an object in the main method. The results of this should compile with scalac and the run with scala³.

The result of this simple conversion is not generally ideal. Any method or case class declarations should generally be pulled out of main. The methods likely should go inside of the object, but outside of main. If those methods are not generally useful, they should be made private. The case classes could go inside of the object where they might or might not be private, depending on how generally useful they are. However, if they truly stand on their own and have meaning, they should go outside the object and into a separate file bearing their name.

The results of this modification might not compile. That will depend on the quality of the original code and whether you used variables that were declared outside of in those methods. If you use variables defined outside of the methods in their body, you have one of two choices. Generally your first choice should be to pass those variables in by adding extra parameters to the method. If a variable really deserves to be a data member/property of the object, it can be moved up a level so it too is in the object, but not in main.⁴

Your goal for this exercise is to run through this process on a number of scripts that you wrote earlier in the book. When you do this it is recommended that you make a subdirectory for each script you are converting, then copy files into there. This way you not only preserve the original script, you make it easier to compile that single application. Doing this on a number of scripts will really help to build your feel for how this new approach differs from what we had been doing previously.

3. Another thing that you can do to help you get used to some aspects of the object-oriented model is to convert case classes over to normal classes. This is generally a less significant modification, but it will require some changes in other parts of the code such as forcing you to use new when instantiating an object. You will also lose the copy method.

While converting scripts to applications has some general use to it, keep in mind that not all case classes need to be changed. The case classes exist in Scala for a reason that goes beyond the educational purposes that have benefited us in this book. It is quite possible that a number of your case classes should ideally remain that way over the long term. Practice with changing them is good for you to see how that matters, but it is not always something you want to do.

4. For any of the things you code as applications, you can put in proper scaladoc comments and then run scaladoc on your source to see the HTML files that are generated.

³Remember that when you run an application with scala you give only the name of the object, not the name of the file. Most of the time the file name should start with the object name so you are just leaving off the .scala.

⁴Note that if a variable is set by user input, it almost certainly needs to stay in main. Having singleton objects that request users to enter input will lead to very odd and unexpected behaviors in larger programs.
