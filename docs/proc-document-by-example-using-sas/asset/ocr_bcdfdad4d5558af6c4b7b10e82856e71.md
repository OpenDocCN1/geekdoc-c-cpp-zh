```
ods html file="Program10_9.html" style=defaultbigger;
proc document name=mylib.quickstart;
list; /* default is levels=1 */
run;
quit;
ods html close;
```

The output 10.7 shows that despite the use of a LINK TO statement, the listing shows no objects with type='Link', as it did with the default, soft, links.

# Output 10.7: Results from Program 10.9

# Hard Links are EXACTLY the same as Output Objects

Listing of: \Mylib.Quickstart\
Order by: Insertion
Number of levels: 1

| Path | Type |
|---|---|
| Contents#1 | Dir |
| Univariate#1 | Dir |
| Means#1 | Dir |
| Freq#1 | Dir |
| miniprt#1 | Table |

You have seen some concrete examples of both hard and soft links, so it is helpful at this point to discuss in further detail, the difference between hard and soft links. A metaphor that might be helpful for understanding the difference is the situation of keeping your eye on your bag at the airport while traveling with family. See Figure 10.1 for details. As any traveler well knows, many bags look alike, and there is a possibility that somebody may walk off with yours. So, your three kids, serving as the analogy for hard links, agree to keep their hands on your suitcase. So long as at least one hard link exists, one hand is always on the bag and nobody will walk off with it.

# Figure 10.1: Hard and Soft Links Explained