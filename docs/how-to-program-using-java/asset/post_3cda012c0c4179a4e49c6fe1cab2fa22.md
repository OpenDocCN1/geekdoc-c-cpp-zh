
- The bowling average – the number of runs conceded for each wicket taken.
- The run rate – the average number of runs conceded in each over.

Buddy decides that some sort of database system is needed. He wants to be able to enter the name and score of each duck and would then like the system to calculate the various statistics. He can then collect these and pass them to the ducks' selection committee.

Armed with all this information the first step is to identify and design the classes that will be needed.

## The classes

This is not as simple as it might seem. The obvious candidate would seem to be to have a class where each object would represent one match. This would correspond closely with the information that is currently collected, and Buddy would enter the details of each match. A program could then be written to process a collection of these objects to produce the statistics required.

This is possible, and it would work. But if we examine the requirements more closely this may well not be the best way. The task of finding the total number of runs scored by a duck, for example, would involve examining the scores from each match to see whether or not the duck played and keeping some sort of running total. Again, this is possible and it would work, but it is starting to seem complicated.

A closer look at the requirements shows that all the results that have been asked for are details (attributes, even) of the duck. There is no need to display anything that might be an attribute of a match, such as the name of the winning team, for example. The total number of runs scored could simply be kept as an attribute of a duck, something that seems much neater and simpler.

The program that follows could have been written using either of these approaches. We have chosen one particular route, but the alternative is in many ways equally valid. Object-oriented design is sometimes like this; if there was a 'right' answer already available to implement one possibility we might well have chosen it.

The class will represent ducks, and we will call it Duck. It could, of course, equally well been called Cricketer or even CricketingDuck; it all comes down to preference as usual, and we tend to prefer short names to save on typing! This is the only class in this problem.

The next stage is to identify the attributes. There are four that we can see immediately from the requirements:

- Name
- Batting average
- Bowling average
- Run rate

We obviously need to store each duck's name so that they can be identified (and we will assume that each duck has a different name). It would be possible to store each of the last three of these values as attributes, but again there is a decision to be made. These are final values, based on others. Suppose that we knew a duck's batting average and had a new score; to update the average we need to know the duck's total number of runs, a number that we do not currently have.

These three numbers are actually derived from other attributes, and it is these values that we must store. To recap how these values are calculated:

- Batting average is the total number of runs scored divided by the number of innings.²
- Bowling average is the total number of runs conceded while bowling divided by the number of wickets taken.
- Run rate is the number of runs conceded divided by the number of overs bowled.³

So we need to store the values that are needed to calculate the averages; these are all integers. There is no need to store the averages themselves, of course. They can simply be calculated as and when they are needed. Finally, we need to store the duck's name (a string). Buddy also stores the name of the duck's team. While there is no immediate need for this information, we may as well add it in since it could come in useful in the future. We will assume that ducks do not change teams.

With the attributes identified we need to move on to the methods. This is not too complicated. Obviously each attribute will need a selector and a mutator⁴ but appropriate methods will need to be added so that the required program can be implemented. Also, it is probably a good idea to add methods that will become useful in future programs, even if they are not needed in the particular program that is required first.

When identifying the methods it is important to separate them from the functions that will be needed in the programs. A method is attached to a single instance of a class while functions in programs may well process collections of instances. For example, we might well expect that at some point Buddy is going to want to sort the ducks into some order. A sorting function will obviously be needed to do this but this is part of the program and not part of the class; it will provide the sorting algorithm. The only methods needed for this sorting process are ones to return the required averages of an individual duck since this is used as the basis for the sort.

Since averages are clearly of great interest it also makes sense to implement a method to output them all in some neat format. So that this can be used in any program this should not actually do the output itself; rather it should return a suitable string that can be processed in any way required.

## Defining the Duck class

With the attributes and methods identified, starting to implement the Duck class is straightforward. The attributes will all be declared as private:

```
// Personal Information
private String name;
private String team;
```

2 Cricket buffs will realise that we are ignoring the complexities of “not out” innings; averages are usually calculated using only completed innings (that is innings when the player is out).

3 Again, we are assuming that all overs are completed.

4 It is possible that the programs won’t need all of these, but there are sufficiently few attributes that they might as well all have a selector and a mutator.

```
// Bowling Figures
private int overs;
private int wickets;
private int runsConceded;

// Batting Figures
private int innings;
private int runsScored;
```

Now for the methods. There will obviously need to be a constructor, and a decision needs to be made on whether to set any initial values. It seems reasonable to set all the numeric values to 0, but there are no obvious initial values for the strings. The constructor is therefore just a collection of assignment statements:

```
public Duck ()
{
overs = 0;
wickets = 0;
runsConceded = 0;
innings = 0;
runsScored = 0;
}
```

The selectors come next. The pattern for these is very familiar by now, so here is just one example:

```
public void setName (String newName)
{
name = newName;
}
```

The mutators for the attributes are similarly familiar. For example:

```
public int getOvers ()
{
return overs;
}
```

There will be one selector and one mutator for each of the attributes; they are included in the complete listing at the end of this section.

Now we come to the statistics that we plan to derive from these values. There is a lot of division here, so we will need to be on the look out for attempted division by 0 errors. The values involved are all integers, so we will also need to take care to convert the resulting averages to floating-point values.

The bowling average is the number of runs conceded divided by the number of wickets taken:

```
runsConceded / wickets
```

These values are both integers, so a cast is needed to make sure that the result is returned as a floating-point value. The simplest way to do this is to cast the runsConceded value to a double:

```
(double) runsConceded / wickets
```

Nearly there. The remaining problem is that an error would now occur if the value of wickets was 0. Let's look at the complete method so far to see why this is a potential problem:

```
public double getBowlingAverage ()
{
    return ( (double) runsConceded ) / wickets;
}
```

This method can only return a number. We don't want to start displaying error messages here since we don't know any details of how the programs using the method might be written; it is quite possible that the programs will trap the error before calling the method. The simplest solution, and the one that most programmers would adopt when faced with problems like this, is to return a value that clearly is an error. The program using the method can examine the value returned if it needs to detect the error. Here an average of -1 is clearly an error, so we will return that⁵ The complete method now becomes:

```
public double getBowlingAverage ()
{
    if (wickets == 0) {
        return -1.0;
    }
    else {
        return ( (double) runsConceded ) / wickets;
    }
}
```

The other two methods required for the derived values follow exactly the same pattern. They both need the cast, and they both need to handle the possibility of a division by 0. They are included in the complete listing.

Finally, there is the method for output, or rather the method that produces a string that could be output. This does not stop a programmer implementing another way of doing this in a program, of course; the values can still be accessed directly via the selectors. The point of this method is to provide generic output that can be used in many situations.

The precise way in which the values were displayed is not especially important, but the following would produce something reasonably neat:

```
public String getFigures ()
{
    String temp = "";
    temp += "****** Statistics for " + name + "\n";
    temp += "    (of team " + team + ") ******\n\n";
    temp += "    Total innings batted: " + innings + "\n";
    temp += "    Total runs scored: " + runsScored + "\n";
    temp += "    Batting average: " + getBattingAverage() + "\n\n";
    temp += "    Total overs bowled: " + overs + "\n";
    temp += "    Wickets taken: " + wickets + "\n";
    temp += "    Runs conceded: " + runsConceded + "\n";
    temp += "    Bowling Average: " + getBowlingAverage() + "\n";
    temp += "    Run Rate : " + getRunRate() + "\n";
    for (int i = 0; i < name.length(); i++) {
        temp += "*";
    }
}
```

5 Actually, we will return -1 since a floating-point value is needed.
