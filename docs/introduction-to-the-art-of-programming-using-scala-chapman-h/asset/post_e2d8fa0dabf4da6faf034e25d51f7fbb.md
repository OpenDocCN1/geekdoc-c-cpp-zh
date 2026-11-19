
## 16.1 Basics of Object-Orientation

The basic idea of an object is that it is something that contains both data and the functionality that operates on that data. We grouped data originally with tuples and then in chapter 10 we started using `case classes` to group data together in a more meaningful way. What we did not do with either of these was to bind any functionality to them directly. We wrote functions that could operate on them, but it was independent of the data itself. In the case of tuples, we can not bind the functionality into objects. `case classes` do allow us to do this, we simply did not.

In this chapter we will learn how to do properly object-oriented programming in Scala. This is the model that we will use through the rest of the book as well. Scala is a CLASS-BASED object-oriented programming language. That means that programmers create classes in their programs and those classes define types that are used to make objects. We already saw how the `case classes` that we made defined new types. We did not put anything in them though except some data elements that we wanted any function to be able to access.

The `case` keyword in front of a `class` keyword worked well for our needs in chapter 10, but it is not required to define a class. We will be writing normal classes now and only using `case classes` when they are called for. The way that you should think of a `class` is as a blueprint for an object. The class tells Scala what goes into the objects of that type and what type of functionality those objects should have. The syntax for a `class` is as follows.

```
class TypeName(arg1:Type1, arg2:Type2, ...) {
 // Methods and Members
}
```

As you can see, the only things that are different between this and the `case classes` we have already worked with is the lack of the keyword `case` and the curly braces with stuff in them after the `class`. These curly braces, like all curly braces in Scala, define a new scope. This scope is associated with the `class` and anything you want to put in the class goes inside of them. There should be nothing too surprising about that.

### 16.1.1 Methods and Members

Inside of the `class` you can write code exactly the way you have anyplace else. There are small differences that will be discussed and the meaning and terminology changes a bit. When you write a variable declaration with `val` or `var` inside the body of a `class`, that is now a member declaration. It is data that is stored in the objects created from that class. When you use `def` to create a function, you call it a method because of its scope in the class and the fact that it is something that you will be able to call on objects created from this class. Any statements that you write that are not declarations of members (`val` or `var`) or methods (`def`) will simply be run when an object of this type is instantiated.

To see how this works, we will write a little script that includes a `class` declaration. For the class we will go back to the concept of grades in a course and write the `class` to represent a student. Here is a first draft of the `class` with some lines that use the class.

```
class Student(name:String,id:String) {
 var tests = List[Double]()
 var quizzes = List[Double]()
 var assignments = List[Double]()
 def testAverage = tests.sum/tests.size
 def quizAverage = quizzes.sum/quizzes.size
 def assignmentAverage = assignments.sum/assignments.size
}
```

```
val john = new Student("John Doe", "0123456")
john.tests ::= 78
john.tests ::= 85
println(john.testAverage)
```

The class begins with a class declaration that looks a lot like a `case class` and really is not too different from a `def`. After the keyword `class` is the name of the type, in this case `Student`. This is followed by a list of parameters to the class. In this case we have two `String`s called `name` and `id`. The body of the `class` is denoted with curly braces and inside of the curly braces we have three member variable declarations for grades and three method declarations for taking averages. More will need to be added, but we need to explore what this really means before we can do that.

After the class declaration are four lines of code. The first declares a variable called `john` that is set to be a new `Student` with the name `John Doe` and a student number of `0123456`. The second and third statements adds two test grades of 78 and 85 to this student. While this is simple, it is not clear that we really want the grades to be this accessible. We will talk more about that later. The last statement in the script prints the average for the tests by calling the `testAverage` method.

#### 16.1.1.1 Parameters as Members

Everything in this example should seem fairly straightforward. It really does not look much different from things that we have done before. This would change though if we try to make the print statement a bit more informative.

```
println(john.name+ has a "John.testAverage" test average.")
```

If you change the `println` to this and run the script you will get an error message that might not make much sense to you.

```
ScalaBook/ch7.scala:15: error: value name is not a member of this.Student
println(john.name+ has a "John.testAverage" test average.")
                                                ^
one error found
```

You should definitely find this surprising. This would have worked for a `case class`. Indeed, if you put the `case` keyword at the beginning of the `class` declaration this works fine. It is worth exploring why it does not work without the `case` keyword and how we can fix it.

The error message tells us that `name` is not a member of `Student`. This is because, by default the arguments passed into a `class` are not turned into members. The logic behind this is that members have to be stored by each instance of the `class` that is created, so extra members consume memory. Even if they do have to be remembered, they will not be visible to any code outside of the `class`. For example, if you add the following method into the class you can call it to get the last name, but you still can not get the name itself.

```
def lastName = name.split(" ").last
```

If you want an argument to be a member simply put `val` or `var` before the name. It will then become a member with the proper behavior for either a `val` or a `var`. For our Student class we likely want both to be constant so we should change the class declaration to the following.

```
class Student(val name:String,val id:String) {
```

If you make this change you can use the print statement shown above without an error.

#### 16.1.1.2 Visibility

The possibility of things being visible or not is pretty much new to us, but it is a very important aspect of object-oriented programming because it allows you to hide details of the way an object works away from the code that uses the class. The value of this is that you can change those details without causing problems for the code that depends on the class to work. In the case of member data, you can also hide away details that you do not want other parts of code to have free access to.

A great demonstration of this last part comes in the form of a bank account. Let us consider the simplest possible class that we might write to represent a bank account.

```
class Account {
    var balance=0
}
```

This class does not take any arguments when it is constructed and, as a result, the parentheses have been left off. It has one piece of member data, an Int for the balance. As you might recall from chapter 3, money should be stored in Ints because the arithmetic of the Double type is inaccurate due to the limited precision. This representation is simple, but it has a significant drawback. The member balance is a var that can be set by any code that gets hold of an Account object. For a real bank program that would not be acceptable. The balance can not just be any value. For example, negative numbers generally are not allowed. In addition, changes to the balance are typically supposed to happen in specific operation, deposits and withdrawals. Those operations can enforce certain rules and, for a real bank, would log any changes to the balance so that it is possible to go back and figure out what happened. While we could make functions for those operations, there would be nothing that forces programmers to use them. It would be possible for a programmer to "get lazy" at some point and access the balance directly. The results of this in banking software could be quite extreme.

The ability to force access to data to occur through certain methods is one of the most significant capabilities of object-orientation as a way of improving software construction and controlling complexity. The real benefit of this capability is to take responsibility for proper usage away from the users of the objects. If the only ways to use the object are through methods or data that is safe for them to use, then they know they can not mess it up and do not have to worry about that. Instead, they can focus on the logic that they are working on.

So how do we accomplish this in our classes? We do it by setting the visibility of members. There are three main levels of visibility in Scala and they are very similar to what you will find in other class-based object-oriented languages.

- Public - This means that something can be accessed by any code inside of outside of the class. In Scala this is the default visibility for elements so there is no keyword for it.

- private - This means that the member can only be accessed inside the class. Attempts to get to the member outside of the class will result in a syntax error. If
