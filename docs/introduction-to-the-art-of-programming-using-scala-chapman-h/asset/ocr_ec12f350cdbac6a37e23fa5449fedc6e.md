```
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

# 16.1.1.1 Parameters as Members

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

If you want an argument to be a member simply put `val` or `var` before the name. It will then become a member with the proper behavior for either a `val` or a `var`. For our `Student`