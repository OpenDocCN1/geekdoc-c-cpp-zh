```
strncmpi('yes', 'YES', 1)
name = "Smith, Carly";
ind = findstr(name, ',');
first = name(1:ind-1)
last = name(ind+2:end)
[f rest] = strtok(name, ',')
l = rest(3:end)
```

# QUICK QUESTION!

The function date returns the current date as a string (e.g., 07-Feb-2011). How could we write a function to return the day, month, and year as separate output arguments?

Answer: We could use strrep to replace the '-' characters with blanks, and then use strtok with the blank as the default delimiter to break up the string (twice), or more simply we could just use strtok and specify the '-' character as the delimiter.

```
separatedate.m
function [today, todaymo, todayyr] = separatedate
% separatedate separates the current date into day,
% month, and year
% Format: separatedate or separatedate()
[today rest] = strtok(date, '-');
[todaymo todayyr] = strtok(rest, '-');
todayyr = todayyr(2:end);
end
```

Since we need to separate the string into three parts, we need to use the strtok function twice. The first time the string is separated into '07' and 'Feb-2011' using strtok. Then, the second string is separated into 'Feb' and '2011' using strtok (Since leading delimiters are ignored the second '-' is found as the delimiter in 'Feb-2011'). Finally, we need to remove the '-' from the string '2011'; this can be done by just indexing from the second character to the end of the string.

Note: No input arguments are passed to the separatedate function; instead, the date function returns the current date as a string. Also, note that all three output arguments are strings.

An example of calling this function follows:

```
>> [d m y] = separatedate
d =
07
m =
Feb
y =
2011
```