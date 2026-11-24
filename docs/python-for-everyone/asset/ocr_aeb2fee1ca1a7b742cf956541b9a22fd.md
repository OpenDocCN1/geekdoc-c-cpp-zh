# Figure 2
An Inheritance Diagram

![](bbox=[0.46, 0.085, 0.6, 0.25])

Because Car is a subclass of Vehicle, you can call that function with a Car object:

```
myCar = Car( . . . )
processVehicle(myCar)
```

Why provide a function that processes Vehicle objects instead of Car objects? That function is more useful because it can handle any kind of vehicle (including Truck and Motorcycle objects). In general, when we group classes into an inheritance hierarchy, we can share common code among the classes.

In this chapter, we will consider a simple hierarchy of classes representing questions. Most likely, you have taken computer-graded quizzes. A quiz consists of questions, and there are different kinds of questions:

+   • Fill-in-the-blank
+   • Choice (single or multiple)
+   • Numeric (when an approximate answer is ok;
+     e.g., 1.33 when the actual answer is 4/3)
+   • Free response

Figure 3 shows an inheritance hierarchy for these question types.

![](bbox=[0.72, 0.42, 0.92, 0.54])

We will develop a simple but flexible quiz-taking program to illustrate inheritance.

![](bbox=[0.28, 0.65, 0.85, 0.92])

# Figure 3
Inheritance Hierarchy
of Question Types