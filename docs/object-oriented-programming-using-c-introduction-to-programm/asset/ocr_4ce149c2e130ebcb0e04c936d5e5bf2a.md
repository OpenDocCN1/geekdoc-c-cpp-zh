Within the for loop, the nextSessionMonth variable is incremented. If this action brings the month to 13 (greater than MONTHS_IN_YEAR), then subtract 12 from the month value (forcing it to 1) and add 1 to the year value. Then display the details of the next hypnosis session.

> To keep this application simple, it will not check for end-of-month problems. For example, if a client's first appointment is 1/30, the next one will be scheduled for 2/28 even though that is not a valid date.

```
for(count = 2, nextSessionMonth = aClient.firstSessionMonth,
nextSessionYear = aClient.firstSessionYear;
count <= aClient.numSessions; ++count)
{
nextSessionMonth += 1;
if(nextSessionMonth > MONTHS_IN_YEAR)
{
nextSessionMonth -= MONTHS_IN_YEAR;
++nextSessionYear;
}
cout << "Session #" << count << <<
" is on: << nextSessionMonth <<
"/" << aClient.firstSessionDay <<
"/" << nextSessionYear << endl;
}
```

Add a return statement and the closing curly brace for the program.

+   10. Save the file as HypnosisCenter.cpp.

+   11. Compile and execute the program. Figure 4-37 shows a typical execution. When a four-appointment client begins sessions on 11/7/2009, the next three appointments are on 12/7/2009, 1/7/2010, and 2/7/2010.

![](bbox=[0.03, 0.66, 0.63, 0.89])

Figure 4-37 Typical execution of the HypnosisCenter application