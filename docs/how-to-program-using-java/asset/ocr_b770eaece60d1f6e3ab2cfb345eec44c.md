```
+ getRemainder(num, size)
+ " substitutes.";
}
```

```
public static void main (String args[])
{
CricketScheduler cs=new CricketScheduler ();
int numBuckets = 36;
final int TEAMSIZE = 11;
cs.printInfo (numBuckets, TEAMSIZE);
}
```

Where is the potential error and what can Cilla do about it?

The error is fairly obviously in the method that does the division:

```
public int getNumTeams (int num, int size)
{
return num / size;
}
```

This method (which is intentionally using integer division) will encounter an error if the parameter `size` is 0. This is not an especially likely error at the moment, especially as the size of the teams is currently defined as `final` and so cannot change. Nevertheless the method (or the whole class) might at some point be used in another program, so the possible error should be trapped and dealt with.

The check is a simple conditional statement:

```
if (size==0) {
// size is invalid
}
```

But the question now arises of what to return if the error is detected. The method has to return an integer, so presumably some integer value that indicates an error is required. For this example, we'll just make the method return `-1`, a value that is clearly nonsense. And just to be thorough we'll also make sure that any negative values of `size` (which are clearly also nonsense) also result in an error.

The method now becomes:

```
public int getNumTeams (int num, int size)
{
if (size==0 || size<0) {
return -1;
}
else {
return num / size;
}
}
```

Or, and perhaps more neatly:

```
public int getNumTeams (int num, int size)
{
if (size>0) {
```