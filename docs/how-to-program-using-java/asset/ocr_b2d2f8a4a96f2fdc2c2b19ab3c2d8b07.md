```
public static void main(String args[])
{
    CricketingDucks cd = new CricketingDucks ();
    cd.enterStats ();
    cd.printNeatly ();
}
}
```

![](bbox=[0.25, 0.2, 0.75, 0.36])

11.1 Bruce's Borrower class would be much more usable if it were possible to assign values to the attributes in the first place! Write some methods to do this – you might even consider using the constructor for part of this exercise.

11.2 Now extend the class again so that the user can enter values at the command line. Do this with interactive input, which we saw in Chapter 9.

11.3 Buddy's aim is to create a program that will work out the duck's batting and bowling averages. Extend the class with a method that calculates the bowling average (the number of runs conceded divided by the number of wickets). Remember to extend the toString method to contain this new value, and use the main method to test your new method.

11.4 Following the same procedure, add a method to calculate the batting average. This is the number of runs divided by the number of completed innings (the number of innings less the number of not out innings).

11.5 Now write a program that makes use of the class. The program should read in values for each of the attributes and should display the bowling and batting averages.