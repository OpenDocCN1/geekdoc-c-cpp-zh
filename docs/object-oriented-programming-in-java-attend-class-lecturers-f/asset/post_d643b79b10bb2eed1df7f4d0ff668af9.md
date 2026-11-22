
![](img/6ec362c19fdbeea7adcd81233ec12ee4_86_0.png)

Note the output. Whenever we want to initiate a child class object, the parent class constructors called automatically first. This is why, Child class constructor called Parent class constructor first. Similarly, our GrandChild class constructor called its parent (i.e. Child class constructor) which in turn called its parent (i.e. Parent class constructor) constructor first.

## Use of static keyword

1. Suppose you have formed a cricket team. Now your team is going to play against an opponent team. You must be aware of the fact that which team will bat (or bowl) first will be decided through the toss and you need to send your captain for that. So, at first, you must elect a captain. At the same time, you must be aware that you can select one and only one captain. So, if you do not have any such captain, you will select one and send him for toss. Otherwise, you simply send the already nominated captain for the toss. Can you design this?

## UML Class Diagram:

![](img/6ec362c19fdbeea7adcd81233ec12ee4_86_1.png)

## Implementation:

```
package javaclassnotes.assignments;

class NominateACaptain
{
private static NominateACaptain _captain;
//We make the constructor private to prevent the use of “new”
private NominateACaptain() { }
// public static synchronized MakeACaptain getCaptain()
public static NominateACaptain getCaptain()
{
// Lazy initialization
if (_captain == null)
{ _captain = new NominateACaptain();
System.out.println("We have selected the captain for our team");
}
else
{
System.out.print(" We already have a Captain.");
System.out.println(" We'll send for the toss.");
}
return _captain;
}
}

class StaticAssignmentDemo
{
public static void main(String[] args)
{
System.out.println("***Static Assignment Demo**\n");
System.out.println("Trying to make a captain for our team");
NominateACaptain c1 = NominateACaptain.getCaptain();
System.out.println("Trying to make another captain for our team");
NominateACaptain c2 = NominateACaptain.getCaptain();
if (c1 == c2)
{
System.out.println("c1 and c2 are same instance");
}
}
}
```

## Output:

```
***Static Assignment Demo***
Trying to make a captain for our team
We have selected the captain for our team
We have selected the captain for our team
We already have a Captain. We'll send for the toss.
c1 and c2 are same instance
```

## FAQ

Now it is the time to test your understanding. Please go through the questions. If there is any doubt, please go back to the respective topic.

- 1. What is a class?
- 2. What is an object?
- 3. Differentiate between object and reference?
- 4. Can we implement multiple inheritance in Java?
- 5. Can we implement hybrid inheritance in Java?
- 6. Differentiate between an abstract class and an interface.
- 7. Differentiate between method overloading and method overriding.
- 8. How you can implement dynamic polymorphism in Java?
- 9."Package statement should always come on top"-is it true?
- 10. What is JVM?
- 11. Differentiate between JRE and JDK.
- 12. What is an inner class?
- 13. How you can create a static class in java?
- 14. How you can implement abstraction and encapsulation in Java?
- 15. Differentiate between a static binding and a dynamic binding in Java.
- 16. What is use of “super” in Java?
- 17. What is the use of “this” in Java
- 18. What is use of “default” in Java?
- 19. Can you an abstract class without an abstract method?
- 20. Can you inherit constructors?
- 21. What is the use of “final” in Java?
- 22. Differentiate between an instance method and a class method (static method)?
- 23. Can you create a static block? What is its use?
- 24. What is the default package in Java?
- 25. Does java support pointers?

## Reference

- http://www.javatpoint.com/
- http://www.tutorialspoint.com/
- http://beginnersbook.com/
- https://docs.oracle.com/javase/tutorial
- http://freefeast.info/difference-between/difference-between-runtime-polymorphism-and-compile-time-polymorphism/
- http://www.javabeat.net/what-is-the-difference-between-jvm-and-jdk/
- http://www.geeksforgeeks.org/static-class-in-java/
- http://javarevisited.blogspot.in/2015/04/3-ways-to-prevent-method-overriding-in.html
- http://mindprod.com/jgloss/interfacevsabstract.html
- http://www.programmerinterview.com/index.php/java-questions/interface-vs-abstract-class/
- http://www.javaworld.com/article/2077421/learn-java/abstract-classes-vs-interfaces.html

## Acknowledgements

My sincere thanks to my family, my friends, my great teachers and to all of them who supported this project directly or indirectly. Though it is my book but I believe that with the help of these extraordinary people only, I was able to complete this work. Again thanks to all of them who helped me to fulfil this project to motivate others in Java.

## About the Author

Vaskaran Sarcar (ME (Software Engineering), MCA, B Sc. (Math)) is a Senior Software Engineer at Hewlett Packard India Software Operation Pvt. Ltd. He is working at the HP India PPS R&D division since August, 2009. He is also the author of the books- Design Patterns in C#, Design Patterns in JAVA, Java Design Patterns (A revised and enhanced version-coming in December,2015), Operating System: Computer Science Interview Series, Easy manifestation and Sweetheart, You Can Also Manifest Your Goal. He devoted his early years (2005-2007) in teaching in various engineering colleges. Later he got MHRD-GATE Scholarship (India) from 2007-2009. Reading and learning new things are passion for him. You can catch him for any comments, suggestions or further improvements at: vaskaran@rediffmail.com.

###############################################################################
