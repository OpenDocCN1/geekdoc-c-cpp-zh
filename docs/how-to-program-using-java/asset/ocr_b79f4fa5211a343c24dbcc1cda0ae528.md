The final code for this method is:

```
public boolean modifyDuck (String name)
{
    Duck tmpDuck = null;
    char choice = ' ';
    int tmpInt = -1;
    boolean foundDuck = false;
    for (int i = 0; i<ducks.size(); i++) {
        tmpDuck = (Duck)ducks.get(i);
        if (tmpDuck.getName ().equals (name)) {
            foundDuck = true;
            break;
        }
    }
    if (!foundDuck) {
        return false;
    }
    do {
        System.out.println ("");
        System.out.println ("******************************");
        System.out.println ("** T - team **");
        System.out.println ("** S - runs scored **");
        System.out.println ("** I - innings batted **");
        System.out.println ("** C - runs conceded **");
        System.out.println ("** O - overs bowled **");
        System.out.println ("** W - wickets taken **");
        System.out.println ("** Q - return to main menu **");
        System.out.println ("******************************");
        System.out.println ("");
        System.out.print ("Enter choice : ");
        choice = Console.readChar ();
    }
    switch (choice)
    {
        case 'c':
        case 'C':
            System.out.print ("Current figure is "
            + tmpDuck.getRunsConceded ()
            + ". Enter new figure : ");
            tmpInt = Console.readInt ();
            if (tmpInt > tmpDuck.getRunsConceded () ) {
                tmpDuck.setRunsConceded (tmpInt);
            }
            else (
                System.err.println ("ERROR - new figure lower "
                + "than old one!");
            }
            break;
        case 'i':
        case 'I':
            System.out.print ("Current figure is "
            + tmpDuck.getInnings ()
            + ". Enter new figure : ");
            tmpInt = Console.readInt ();
```