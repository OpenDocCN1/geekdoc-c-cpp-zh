emerges that the variable args in the header of the main function:

```
public static void main (Strings args[])
```

is in fact an array of strings.

Now we also know that the first command line argument is stored in args[0], which shows us that the index value starts at 0. This means that the last element in an array might not be quite where it is expected to be!

An unwary programmer wanting to assign a value to the fourth element of the numbers array might write:

```
numbers[4] = 1878; // Error!
```

This illustrates an important property to remember when dealing with arrays. In Java (as in most programming languages), arrays are indexed from 0 upwards. So the first element of the array is referred to using index 0. Similarly, the eleventh element has index 10. More generally, an array with n elements has the first element at index 0 and the last element at index n - 1.

The value used in the array declaration is the size of the array, not the index of the last element. This is a frequent cause of confusion, and new programmers often find themselves trying to access the fifth element of a 4-element array, to no avail. And even experienced programmers aren't immune from this (if they rush things).

It follows that the number of elements in the array is a number that is both useful and interesting. Java lets us extract this value, as we will see in a moment.

Frequently, if this "out-by-one" error exists in your code, your program will crash when you try to run it and will provide an error message complaining about something called an ArrayIndexOutOfBoundsException. This error tells you that the Java interpreter has tried to access an index larger than the size of the array. The compiler will not stop you from trying to go past the end of the array (it isn't possible to spot that this is going to happen when the program is compiled), so this is something the programmer needs to take care of, as many a good program has been flawed by this kind of error. The effects of this error range from simply crashing at inopportune moments to computing the wrong result and continuing blindly on.

Assuming you follow the advice given in the chapter on testing, these errors should be ironed out fairly easy, but it is worth pointing out anyway.

Now for a larger, more useful example. Here's a simple program that makes use of an array.

```
/* ArrayDemo.java - demonstrating a simple array
 Author     : GPH
 Date       : 6th February 2003
 Tested on  : Linux (Red Hat 8.0), JDK 1.4.1
*/
import httpj.*;
public class ArrayDemo
{
   private String names[];
   public ArrayDemo (int numElements)
   {
      names = new String[numElements];
   }
}
```