```
public int getRunsScored ()
{
    return runsScored;
}
```

```
// Some methods to keep the statisticians happy
```

```
public double getBowlingAverage ()
{
    if (wickets == 0) {
        return -1.0;
    }
    else
    {
        return ( (double) runsConceded ) / wickets;
    }
}
```

```
public double getRunRate ()
{
    if (overs == 0) {
        return -1.0;
    }
    else
    {
        return ( (double) runsConceded ) / overs;
    }
}
```

```
public double getBattingAverage ()
{
    if (innings == 0) {
        return -1.0;
    }
    else
    {
        return ( (double) runsScored ) / innings;
    }
}
```

```
public String getFigures ()
{
    String temp = "";
    temp+= "****** Statistics for " + name;
    + " (of team " + team + ") ******\n\n";
    temp+= "    Total innings batted : " + innings + "\n";
    temp+= "    Total runs scored : " + runsScored + "\n";
    temp+= "    Batting average : " + getBattingAverage() +
    "\n\n";
    temp+= "    Total overs bowled : " + overs + "\n";
    temp+= "    Wickets taken : " + wickets + "\n";
    temp+= "    Runs conceded : " + runsConceded + "\n";
    temp+= "    Bowling Average : " + getBowlingAverage () +
    "\n";
    temp+= "    Run Rate : " + getRunRate () + "\n";
    for (int i = 0; i < name.length (); i ++) {
        temp+= "*";
    }
    for (int i = 0; i < team.length (); i ++) {
        temp += "*";
    }
}
```