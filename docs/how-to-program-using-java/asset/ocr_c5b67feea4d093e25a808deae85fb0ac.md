+   - The bowling average – the number of runs conceded for each wicket taken.
+   - The run rate – the average number of runs conceded in each over.

Buddy decides that some sort of database system is needed. He wants to be able to enter the name and score of each duck and would then like the system to calculate the various statistics. He can then collect these and pass them to the ducks' selection committee.

Armed with all this information the first step is to identify and design the classes that will be needed.

# The classes

This is not as simple as it might seem. The obvious candidate would seem to be to have a class where each object would represent one match. This would correspond closely with the information that is currently collected, and Buddy would enter the details of each match. A program could then be written to process a collection of these objects to produce the statistics required.

This is possible, and it would work. But if we examine the requirements more closely this may well not be the best way. The task of finding the total number of runs scored by a duck, for example, would involve examining the scores from each match to see whether or not the duck played and keeping some sort of running total. Again, this is possible and it would work, but it is starting to seem complicated.

A closer look at the requirements shows that all the results that have been asked for are details (attributes, even) of the duck. There is no need to display anything that might be an attribute of a match, such as the name of the winning team, for example. The total number of runs scored could simply be kept as an attribute of a duck, something that seems much neater and simpler.

The program that follows could have been written using either of these approaches. We have chosen one particular route, but the alternative is in many ways equally valid. Object-oriented design is sometimes like this; if there was a 'right' answer already available to implement one possibility we might well have chosen it.

The class will represent ducks, and we will call it Duck. It could, of course, equally well been called Cricketer or even CricketingDuck; it all comes down to preference as usual, and we tend to prefer short names to save on typing! This is the only class in this problem.

The next stage is to identify the attributes. There are four that we can see immediately from the requirements:

+   - Name
+   - Batting average
+   - Bowling average
+   - Run rate

We obviously need to store each duck's name so that they can be identified (and we will assume that each duck has a different name). It would be possible to store each of the last three of these values as attributes, but again there is a decision to be made. These are final values, based on others. Suppose that we knew a duck's batting average and had a new score; to update the average