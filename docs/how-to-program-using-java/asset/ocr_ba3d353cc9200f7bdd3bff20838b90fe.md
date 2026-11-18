```
public void moveNorth ()
{
    y++;
}

public void moveSouth ()
{
    y--;
}

public void moveEast ()
{
    x++;
}

public void moveWest ()
{
    x--;
}

public double distanceFrom(int xPos, int yPos)
{
    int dx=xPos - x;
    int dy=yPos - y;
    return Math.sqrt((double)(dx*dx+dy*dy));
}

public boolean atPosition(int xPos, int yPos)
{
    return x == xPos && y == yPos;
}
}

/** DuckTrafficControl.java - Improved duck tracking program.
   Author : GPH
   Date   : 19th June 2003
   Tested on : Linux (Red Hat 9) , JDK 1.4.2
*/

import htpju.*;

public class DuckTrafficControl
{
    private Duck duck;
    private final int TROLLEY_X = 5;
    private final int TROLLEY_Y = 3;

    public DuckTrafficControl ()
    {
        duck = new Duck ();
    }

    public void run ()
    {
        char choice = ' ';
        System.out.println ("******** Duck Traffic Control Program *********");
        System.out.println ("");
        System.out.print ("Enter duck's name : ");
        duck.setName (Console.readString ());
        System.out.print ("Enter X coordinate for * " + duck.getName () + " * : ");
        duck.setX (Console.readInt ());
        System.out.print ("Enter Y coordinate for * " + duck.getName () + " * : ");
}
```