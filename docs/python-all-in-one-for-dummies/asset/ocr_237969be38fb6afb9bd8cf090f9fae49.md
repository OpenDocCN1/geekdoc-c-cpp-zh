To display this date in a familiar format, use an f-string, like this:

```
print(f"{joined:%m/%d/%Y}")
```

Here is all the code, including the necessary imports at the top of the file:

```
import json, xird
import datetime as dt
# This is the Excel data (no keys)
filename = 'people_from_excel.json'
# Open the file (standard open stuff)
with open(filename, "r", encoding="utf-8", newline="") as f:
    # Load the whole json file into an object named people
    people = json.load(f)

# Dictionaries are in a list, loop through and display each dictionary.
for p in people:
    name = p["Full Name"]
    byear = p["Birth Year"]
    # Excel date pretty tricky, use xird module.
    y, m, d, h, i, s = xird.xldate_as_tuple(p["Date Joined"], 0)
    joined = dt.date(y, m, d)
    balance = "${:,.2f}".format(p["Balance"], ".2f"
    print(f"{name:<22} {byear} {joined:%m/%d/%Y} {balance:>12}")
```

Here is the output, which is neatly formatted and looks more like the original Excel data than the JSON data. If you need to display the data in dd/mm/yyyy format, change the pattern in the last line of code to %d/%m/%Y.

| Name | Year | Date | Balance |
|---|---|---|---|
| Angst, Annie | 1982 | 01/11/2011 | $300.00 |
| Bonåhas, Barry | 1973 | 02/11/2012 | $~123.45 |
| Schadenfreude, Sandy | 2004 | 03/03/2003 | $ .00 |
| Weltschmerz, Wanda | 1995 | 04/24/1994 | $999,999.99 |
| Malase, Mindy | 2006 | 06/05/2005 | $454.01 |
| O'Possum, Ollie | 1987 | 07/27/1997 | $~1,000.00 |
| Pusillanimity, Pamela | 1979 | 08/08/2008 | $12,345.67 |

# Looping through a keyed JSON file

Opening and loading a keyed JSON file is the same as opening an unkeyed file. However, after the data is loaded, it’s a dictionary of dictionaries rather than a list of dictionaries. For example, here is the code to open and load the data we exported from Firebase (the original is shown in Figure 2-4). This data contains hit counts for pages in a website, including the page name, the number of hits to date, the last referrer (the last page that sent someone to that page), and the