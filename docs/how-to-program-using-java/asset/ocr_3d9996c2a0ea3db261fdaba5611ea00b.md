```
)
return num / size;
else (
return -1;
)
```

Or even:

```
public int getNumTeams (int num, int size)
{
if (size <= 0) (
return -1;
)
else (
return num / size;
)
}
```

So this method is now avoiding the error and providing a value that indicates that the error has been spotted. It remains to do something with this value. The getNumTeams method is called by the method that prints out the final information:

```
public void printInfo (int num, int size)
{
System.out.println ("There are " + num
+ " ducks available.");
System.out.println ("This means
* getNumTeams(num, size)
* teams of " + size + ".");
System.out.println ("This leaves "
+ getRemainder(num, size)
+ " substitutes.");
}
```

This method must now make use of the value returned by getNumTeams; it must examine this value and only display results if it is not an error. In fact it is only sensible to display results at all if the value is not an error so the program might as well exit immediately if there is a problem with the data supplied:

```
public void printInfo (int num, int size)
{
if (getNumTeams num, size) == -1) (
System.out.println ("There are + num
+ ducks available.");
System.out.println ("This means
+ getNumTeams (num, size) + teams of *
+ size + ".");
System.out.println ("This leaves "
+ getRemainder(num, size)
+ " substitutes.");
)
else (
System.exit (0);
)
}
```