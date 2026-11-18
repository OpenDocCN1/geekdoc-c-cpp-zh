```
do (
    System.out.println ( "**");
    System.out.printIn ("********** MAIN MENU **********");
    System.out.println ("** A - Add Duck **");
    System.out.println ("** D - Delete Duck **");
    System.out.println ("** M - Modify Duck **");
    System.out.println ("** F - Duck Figures **");
    System.out.println ("** S - Overall Statistics **");
    System.out.println ("** T - Print teams **");
    System.out.println ("** Q - Quit **");
    System.out.println ("**********************************");
    System.out.print ("Enter choice : ");
    choice = Console.readChar ();
)
switch (choice) {
    case 'q':
    case 'Q': break;
    case 'A':
    addDuck (); break;
    case 'D':
    System.out.print ("Enter duck's name : ");
    input = Console.readString ();
    if (removeDuck (input)) {
    System.err.println ("**** ERROR - No such duck+" + " was found! ****\n");
    }
    break;
    case 'm':
    case 'M':
    System.out.print ("Enter duck's name : ");
    input = Console.readString ();
    if (modifyDuck (input)) {
    System.err.println ("**** ERROR - No such duck+" + " was found! ****\n");
    }
    break;
    case 'f':
    case 'F':
    System.out.print ("Enter duck's name : ");
    input = Console.readString ();
    if (getFigures (input)) {
    System.err.println ("**** ERROR - No such duck+" + " was found! ****\n");
    }
    break;
}
```