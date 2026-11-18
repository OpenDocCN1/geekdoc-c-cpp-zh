```
else {
    System.out.println( "Error! No Argument Supplied!" );
}
```

This should keep Bruce properly informed. An alternative strategy would be to make use of Bruce's other maintenance program for this sign – the version that asked him to enter the message. It would be a simple matter to alter the program again so that it asked for a message if none were supplied as an argument.

The new code once again goes in the main method.

```
String msg = "";

// Check the argument, and get a message if needed
if (args.length != 1) {
    System.out.print( "Enter message : " );
    msg = Console.readString();
}
else {
    msg = args[0];
}

// Create an object for the sign
Sign3 brucesSign = new Sign3();

// Set the Message...
brucesSign.setMessage( msg );
// ... and display it.
brucesSign.display();
```

![](bbox=[0.2, 0.52, 0.8, 0.7])

14.1 For each of the following conditions write down a value for the variable for which the condition is true. Try to write down at least two values for which the condition is false; this is always possible?

```
anumber = 1
anumber >= 3.5
achar != 'A'
aNumber < 100
aString.equals( "elvis" )
```

14.2 Examine the following program fragment carefully.

```
int anNumber;
double aDouble = 0.0;
String aString = "ducks";
```