This uses the modulus operator, which, as we learned earlier, gives the remainder when the first operand is divided by the second. This would tell Cilla how many eligible ducks will be at a loose end on Thursday afternoon. This expression is equivalent to the rather more cumbersome:

```
int spareDucks = numDucks - (TEAMSIZE * numTeams);
```

Having said all this, it makes sense to move these calculations into separate methods (getNumTeams and getRemainder, say), so that if the calculations need to change drastically, they can be done once in the method body rather than (potentially) several times in the main method.

Here is the complete program:

```
/* Cricket Scheduler.java - Cilla's cricket scheduling software
Author : GPH
Date : 9th June 2003
Tested on : Linux (Red Hat 8.0), JDK 1.4.1
*/
public class CricketScheduler
{
public CricketScheduler () {}
public int getNumTeams (int num, int size)
{
return num / size;
}
public int getRemainder (int num, int size)
{
return num % size;
}
public void printInfo (int num, int size)
{
System.out.println ("There are " +num+ " ducks available.");
System.out.println ("This means " +getNumTeams(num, size)
+ " teams of " +size+ ".");
System.out.println ("This leaves " +getRemainder(num, size)
+ " substitutes.");
}
public static void main (String[] args)
{
CricketScheduler cs =new CricketScheduler ();
int numDucks = 36;
final int TEAMSIZE=11;
cs.printInfo (numDucks, TEAMSIZE);
}
}
```