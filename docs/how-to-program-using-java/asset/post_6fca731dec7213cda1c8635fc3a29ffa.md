
A simple conditional statement is needed to check whether or not the duck is at the particular point. The implementation is:

```java
public boolean atPosition (int xPos, int yPos)
{
    if (x==xPos && y==yPos) {
        return true;
    }
    else {
        return false;
    }
}
```

This structure in a method is very common. It states that if a certain condition is true the method returns true and otherwise it returns false. It is worth remembering that such a method can also be implemented by simply returning the condition; this example could equally well be written as:

```java
public boolean atPosition (int xPos, int yPos)
{
    return x==xPos && y==yPos;
}
```

This second form is obviously much shorter but some might find it too terse and the longer form clearer. The choice between the two is a question of style and preference.

To illustrate this point about style one last time, this function could also be written:¹

```java
public boolean atPosition (int xPos, int yPos)
{
    if (x==xPos && y==yPos) {
        return true;
    }
    return false;
}
```

This version works because the second return will never be reached if the expression is true.

While all these three versions are equivalent, it would be good practice to choose the one that you prefer and make sure that you always use the same one; good style is consistent.

## Example 2 – Duck summing

Mr Martimme is becoming increasingly concerned about the locations of his ducks. Some of them are very valuable, and it is annoying if they move too far away (and out of sight of Bruce’s sight). Some preliminary work has been done on tracking ducks (in Chapters 11 and 12), and now there will be more.

1 My friend Karim gave me this version when he was checking a version of my C++ book. He would always write methods like this in this way. I never would; I’d use the version that just returns the condition. Style is like that; both approaches are fine as long as we’re both consistent.

The starting point is the existing class for ducks that we have met before. After a lengthy design process, the ducks have shared out the methods to be written. Buddy has been given a method with the specification:

| Name | summon |
|---|---|
| Object type: | Duck |
| Purpose: | Moves one duck to the position of another. |
| Parameters: | A Duck object |
| Values Changed: | The location of the Duck parameter. |
| Side Effects: | Display on the screen. |
| Description: | The Duck supplied as the parameter is moved to the same position as the Duck calling the method. |

## How does he write this method?

First, let's clarify what this method is supposed to achieve. Imagine that elvis and buddy are two Duck objects. This method would move the two to the same position, the idea is that one Duck object “summons” the other. So, to move both to the position of Elvis (although only Buddy would move):

```
elvis.summon (buddy);
```

Obviously this:

```
buddy.summon (elvis);
```

would move Elvis to Buddy’s position, which is rather different to the first version.

This short line contains the identifiers of two Duck objects, which are being used in different ways. The first is being used in the familiar way from all the method calls we have seen before. The second is different; it is a separate object, and it is being used as a parameter.

Now, some attribute values are going to change when the method is called, but this is not going to happen in the ways we have seen before. The method is going to change the values of the attributes of the object passed as a parameter; the values of the attributes of the other object will remain unchanged. This means that the parameter is a reference parameter – the values of its attributes will be changed.

## The heading for the method is:

```java
public void summon (Duck d)
```

The method to move a Duck is moveTo, which has the new position passed as two parameters. We can use this on the parameter:

```
d.moveTo (newX, newY);
```

where newX and newY are two values representing the new position. These values are extracted from the other object:

```
int newX = getX ();
int newY = getY ();
```

and the complete method is:

```java
public void summon (Duck d)
{
  int newX = getX ();
  int newY = getY ();
  d.moveTo (newX, newY);
}
```

An important thing to notice in passing is the different syntax for calling the methods of the parameter as opposed to the current object. Only the first requires a prefix.

This method is all well and good, and would work, but there is a potentially neater way of writing it. There is no need to store the two values in variables; the methods that generate them could just be used as parameters to the method:

```java
public void summon (Duck d)
{
  d.moveTo (getX (), getY ());
}
```

This is certainly neater, not to mention shorter.

## Example 3 – The rusty trolley

Mr Martinne is concerned about a dangerous-looking supermarket trolley that has appeared in the pond where Elois and his friends live. He is especially worried that one of the (valuable) birds may swim into the trolley and so sustain an injury that would reduce their value.

He would like a program that will track each of his ducks and will tell him how far away they are from the trolley. The program should also warn him if a duck hits the trolley.

In order to test the program Elois has once again been fitted with a tracking device. The pond is marked out in units of one metre, and the trolley is in the water at coordinates 5, 3.

The program should prompt Mr Martinne to enter the direction in which the tracking device indicates that Elois has moved. It should then display his distance from the trolley and should print a warning if he is closer than two metres from it. It would provide another warning if he actually swims into it.

What class would be needed for this program? What does the program look like?

A Duck class similar to that in Chapter 13 will be needed for this program. There will need to be two private attributes, one for the x position and one for the y position. It will also be handy to store the name of the duck, so the program can be used to track several ducks without confusion. The following methods will also be needed:

```java
public void moveNorth ()
public void moveSouth ()
public void moveEast ()
public void moveWest ()

public void setX (int newX)
public void setY (int newY)
public int getX ()
public int getY ()

public double distanceFrom (int xPos, int yPos)
public boolean atPosition (int xPos, int yPos)
```

The implementation of these methods is straightforward. The distanceFrom method is the same as in the previous example, and atPosition is as in the first example in this chapter.

The program is on the whole straightforward, but it's worth going through it since it contains almost all the Java we've seen so far:

- Conditional statements are used to check the input values;
- Conditional statements are used to check the duck's distance from the Rusty Supermarket Trolley;
- Loops are used to run the whole program until the user has finished;
- Loops are used to request that the user re-enters incorrect values.

The complete classes and program are below. It is certainly worth spending some time going through them all to make sure that you understand what's going on. If you can, get the program off the web site and play around with it.

```java
/* Duck.java - modified duck class for tracking.
   Author : GPH
   Date   : 17th June 2003
   Tested on : Linux (Red Hat 9), JDK 1.4.2
*/
import htpj.*;
public class Duck
{
   private int x;
   private int y;
   private String name;
   public Duck ()
   {
      x = 0;
      y = 0;
   }
   public void setName (String n)
   {
      name = n;
   }
   public String getName ()
   {
      return name;
   }
   public void setX (int newX)
   {
      x = newX;
   }
   public void setY (int newY)
   {
      y = newY;
   }
   public int getX ()
   {
      return x;
   }
   public int getY ()
   {
      return y;
   }
}
