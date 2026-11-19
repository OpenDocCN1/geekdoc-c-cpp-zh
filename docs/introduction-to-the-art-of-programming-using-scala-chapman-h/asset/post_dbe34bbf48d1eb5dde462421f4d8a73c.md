
## Chapter 10

## Case Classes

- 10.1 User-Defined Types .................................... 230
- 10.2 Case Classes ............................................ 230
- 10.2.1 Making Objects ...................................... 231
- 10.2.2 Accessing Elements .................................. 231
- 10.2.3 Named and Default Arguments (Advanced) ............ 232
- 10.2.4 The copy Method ..................................... 233
- 10.2.5 Case Copy Patterns .................................. 234
- 10.3 Mutable Classes ....................................... 234
- 10.4 Putting it Together ................................... 235
- Tuple Zipped Type (Advanced) ............................... 239
- 10.5 End of Chapter Material ............................... 241
- 10.5.1 Summary of Concepts ................................. 241
- 10.5.2 Self-Directed Study ................................. 241
- 10.5.3 Exercises ........................................... 242
- 10.5.4 Projects ............................................ 243

One of the things that you should have noticed by this point is that there are times when it can be helpful to group pieces of data together. We have seen two ways that we can do this. If all the data is the same type, you could use something like an `Array` or a `List`. The downside of this is that the compiler can not check to make sure that you have the right number of elements. For example, if you want a point in 3-D with x, y, and z coordinates then you would need an `Array[Double]` that has three elements in it. Having more or less could cause the code to break and Scala would not be able to check that until the program was running. The alternative, which also works if the types of the values are different, is to use a tuple. That same 3-D point could be represented as a `(Double, Double, Double)`. While this works reasonably well for a 3-D point, it too has some significant limitations. The main limitation is that being a `(Double, Double, Double)` does not tell you anything about what those three Doubles mean or how it should be used.

To illustrate this, consider some different things that could be represented as three Doubles. One is a point in 3-D. Another closely related one is a vector in 3-D. Either the vector or the point could be represented in Cartesian coordinates, cylindrical coordinates, or polar coordinates and the tuple would not tell you which it is. The three Doubles though could also represent three subaverages for a student’s grade in a class. For example, they might be the test, quiz, and assignment averages. The tuple does not tell you which it is and does not help you at all with keeping things straight.

What is more, the tuple lacks some flexibility and the syntax for getting things out of them is less than ideal. Calling the .1 and .2 methods all through your code can make it difficult to read. Imagine if instead you wanted to represent a full student in a class. Then the tuple might have a `String` and a large number of grades, all of the same type. Keeping track of what numbers are associated with what grades would very quickly become problematic. To get around these limitations, we will consider the use of case classes for grouping data.

### 10.1 User-Defined Types

What we really need to break away from the limitations of using tuples to deal with groupings of data is the ability to define our own types that have meaningful names. Tuples definitely have their place, and they are very useful in those places. However, there are many times when it would be handy to create a type specifically for a particular purpose. Then we could give the type a name that indicated its purpose and have the compiler check for us that we were using that type in the proper way.

User defined types are a common feature in modern programming languages and have been for decades. Scala provides three constructs for creating user-defined types: classes, traits, and singleton objects. For this chapter, in order to keep things simple, we will only consider a specific type one of these, the case class. The others will be covered in detail when we consider object-orientation in full.

Back in section 7.5 we defined a type as a collection of values and the operations that can be performed on them. The user-defined types typically take the form of being collections of other types. This makes them fundamentally similar to just using a tuple. Where they prove to be more than just a tuple is the control they give you in determining what can be done with the types. We will remain somewhat limited in this regard for now, but even with those limitations you should find that our user-defined types provide a significant boost to our programming capabilities.

### 10.2 Case Classes

The simplest way to start with user-defined types in Scala is with case classes. Perhaps the best way to introduce them is to show some examples. We'll start with two that were mentioned above: a 3-D point and a student with some grades.

```
case class Point3D(x:Double, y:Double, z:Double)
```

```
case class Student(name:String,assignments:List[Double],tests:List[Double],quizzes:List[Double])
```

The first one declares a type called Point3D that stores inside of it three different Doubles that are named x, y, and z. The second declares a type called Student that has a name as a String and three different Lists of Double to use as grades.

There can be more to the declaration of a case class, but for now we will limit ourselves to this syntax that begins with the keywords “case class”. After that is the name you want to give the type. This could be any valid Scala name, but it is customary to begin type names with uppercase letters and use camel naming so all subsequent words also begin with uppercase letters. After that is a list of name/type pairs in parentheses. The format of these is just like the arguments to a function. The elements of this list give the names and types of the values stored in this new type.

### 10.2.1 Making Objects

After you have declared a type, you need to be able to create objects of that type. With a case class, you can do this with an expression that has the name of the class followed by an argument list, just like a function call. The two classes listed above could be created and stored in variables with the following lines of code.

```
val p = Point3D(1,2,3)
val s = Student("Mark", Nil,Nil,List(89))
```

The first line makes a point that has x=1, y=2, and z=3 and stores a reference to it in a variable named p. The next line makes a student with the name "Mark" who has no assignment or test grades, but who has an 89 on one test and stores a reference to it in a variable named s.

You could insert the word new and a space after the equals signs so that these lines look like the following.

```
val p = new Point3D(1,2,3)
val s = new Student("Mark", Nil,Nil,List(89))
```

The result of this would be exactly the same. The first syntax is shorter and works for all case classes so we will stick with that in our sample code.1

### 10.2.2 Accessing Elements

In order to be able to use these objects, we must be able to access the different elements in them. This is very simple to do, just use the dot notation to access the elements. So if you want the x value in the Point3D, p that we made above, you would just do this.

```
scala> p.x
res1: Double = 1.0
```

To get the name of the Student you would do this.

```
scala> s.name
res2: String = Mark
```

The dot notation in Scala simply means that you are using something from inside of an object. It could be a method or a value that is stored in the object. For now we will only be concerning ourselves with the values that we store in our case classes.

We could put this to use by writing a function to find the distance between two Point3Ds.

It might look something like this.

```
def distance(p1:Point3D, p2:Point3D):Double = {
 val dx = p1.x - p2.x
 val dy = p1.y - p2.y
 val dz = p1.z - p2.z
 math.sqrt(dx*dx+dy*dy+dz*dz)
}
```

We could also use it to calculate an average for a Student with code like this.

```
def classAverage(s:Student):Double = {
```

1 In Chapter 16 you will learn that normal classes require the use of new by default. To get around this requires writing some code in a companion object, a technique also covered in that chapter.
