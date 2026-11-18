```
```java
public static void main(String args[])
{
    DuckTracker tracker = new DuckTracker ( );
    Sign brucesSign = new Sign ( );
    // get ducky details
    tracker.readDuckInfo ( );
    // print details
    brucesSign.setMessage ( tracker.getStatus ( ) );
    brucesSign.display ( );
}
```
```

This program highlights another advantage of using a class. The program does quite a lot (and behind the scenes some of it is quite complicated!) but it is still remarkably short; a lot of the processing is taking place in the implementation of the methods. Also, assuming you understand what they achieve, you can use methods that use programming techniques that you yourself have not learned yet. The main point is that even if a duck moves too far away certainly uses Java that you have not seen yet.

If you look again at the definition of the class you will see that this program does not use all of the methods defined in this class; this is quite normal. The class will be developed so that it can hopefully be used in many programs and it is far from likely that any one program will need to use all the methods.

# Example 2 – Coots have classes too

Mr Martinirne also uses programs to keep track of the coots on the pond. He is especially interested in the value of each coot, something that is determined by a range of factors combined in incredibly complex formulae. He wants a program that will take the details of two coots and will calculate and display the difference in value between the two.

Bruce has developed a Java class to store details of coots. Its definition is:

```
```java
/* Coot.java - A simple Coot Class.
   Author : Bruce, after AMJ
   Date   : 31st December 2002
   Tested on : Red Hat 7.3, JDK 1.4.0
*/
public class Coot
{
   // Attributes
   private String name;
   private int x, y;
   private int age;
   private int height;    // in cm
   private double weight; // in oz
   // Constructor
   public Coot( )
   {
   }
   // Methods
```
```