```
val ns = s.copy(tests = 99 : s.tests)
```

This gives us back a new Student who is the same as the one we had in s, only it has a test grade of 99 in addition to the quiz grade of 89 it had originally.

You can specify as many or as few of the fields in the case class as you want. Whatever fields you give the names to will be changed to the value that you specify. If you leave the parentheses empty, you will simply get a copy of the object you have originally.

# 10.2.5 Case Class Patterns

Another capability that comes with case classes is that you can use them in patterns. This can be used as a simple way to pull values out of an instance or to select between objects in a match. As an example of pulling out values, consider the following code using Point3D.

```
for(Point3D(x,y,z) <- points) {
  // Do stuff with x, y, and z.
}
```

This is a for loop that runs through a collection of points. Instead of calling each point with a name like point, this pulls out the values in the point and gives them the names x, y, and z. That can make things shorter and more clear in the body of the loop.

As an example of limiting what is considered, we can use another for loop that goes through a course full of students.

```
for(Student(name,_,List(t1,t2,t3),_) <- courseStudents) {
  // Processing on the students with three test grades.
}
```

This does something with patterns that we have not seen before, it nests them. You can nest patterns in any way that you want. This is part of what makes them extremely powerful. In this case, the assignment and quiz grades have been ignored and the loop is limited to only considering students with exactly three test grades. Those grades are given the names t1 , t2 , and t3. That could also have been specified with the pattern t1::t2::t3::Nil. Students who have more or fewer test grades will be skipped over by this loop.

# 10.3 Mutable Classes

case classes are not the only option you have when creating classes. We will go into the full details of classes in chapter 16. There are some applications for which you do not need the full power classes can provide, but you would like to have fields in the class that are mutable. Remember that every field in a case class is like a val so the case class is generally immutable. The only way the value of something in a case class can change is if one of the fields references a mutable value like an Array.

When you want to make objects with mutable fields, you need to leave off the case keyword and just define a class. To be able to use the fields, given what you currently know, each one will need to be preceded by either val or var. If you put val before a field its value will not be allowed to change. If you use var, the field will be allowed to change. So if you have objects that truly need to be altered because they change very rapidly and