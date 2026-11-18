we need to know the duck's total number of runs, a number that we do not currently have.

These three numbers are actually derived from other attributes, and it is these values that we must store. To recap how these values are calculated:

+   - Batting average is the total number of runs scored divided by the number of innings.?
+   - Bowling average is the total number of runs conceded while bowling divided by the number of wickets taken.?
+   - Run rate is the number of runs conceded divided by the number of overs bowled.

So we need to store the values that are needed to calculate the averages; these are all integers. There is no need to store the averages themselves, of course. They can simply be calculated as and when they are needed. Finally, we need to store the duck's name (a string). Buddy also stores the name of the duck's team. While there is no immediate need for this information, we may as well add it in since it could come in useful in the future. We will assume that ducks do not change teams.

With the attributes identified we need to move on to the methods. This is not too complicated. Obviously each attribute will need a selector and a mutator4 but appropriate methods will need to be added so that the required program can be implemented. Also, it is probably a good idea to add methods that will become useful in future programs, even if they are not needed in the particular program that is required first.

When identifying the methods it is important to separate them from the functions that will be needed in the programs. A method is attached to a single instance of a class while functions in programs may well process collections of instances. For example, we might well expect that at some point Buddy is going to want to sort the ducks into some order. A sorting function will obviously be needed to do this but this is part of the program and not part of the class; it will provide the sorting algorithm. The only methods needed for this sorting process are ones to return the required averages of an individual duck since this is used as the basis for the sort.

Since averages are clearly of great interest it also makes sense to implement a method to output them all in some neat format. So that this can be used in any program this should not actually do the output itself; rather it should return a suitable string that can be processed in any way required.

# Defining the Duck class

With the attributes and methods identified, starting to implement the Duck class is straightforward. The attributes will all be declared as private:

```
// Personal Information
private String name;
private String team;
```

2 Cricket buffs will realise that we are ignoring the complexities of “not out” innings; averages are usually calculated using only completed innings (that is innings when the player is out).

3 Again, we are using to assume that all overs are completed.

4 It is possible that the programs won’t need all of these, but there are sufficiently few attributes that they might as well all have a selector and a mutator.