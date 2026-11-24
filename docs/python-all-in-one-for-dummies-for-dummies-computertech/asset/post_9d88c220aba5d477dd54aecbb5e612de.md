
characters in the data to preserve. You can also use newline="" to avoid bringing in the newline character at the end of each row, which isn't really part of the data. It's just a hidden character to end the line when displaying the data on the screen.

To load the JSON data into Python, come up with a variable name to hold the data (we'll use people) and then use json.load() to load the file contents into the variable, like this:

```
import json

# This is the Excel data (no keys)
filename = 'people_from_excel.json'

# Open the file (standard file open stuff)
with open(filename, 'r', encoding='utf-8', newline='') as f:
    # Load the whole json file into an object named people
    people = json.load(f)
```

Running this code doesn't display anything on the screen. However, you can explore the people object in a number of ways using print() un-indented print statements below this last line. For example this

```
print(people)
```

... displays everything that's in the people variable. In the output, you can see it starts and ends with square brackets ([ ]), which tells you that people is a list. To verify this, you can run this line of code:

```
print(type(people))
```

When you do, Python displays <class 'list'>, which tells you that the object is an instance of the list class. In other words, it's a list object, although most people would just call it a list.

```
<class 'list'>
```

Because it's a list, you can loop through it. Within the loop you can display the type of each item, like this:

```
for p in people:
    print(type(p))
```

The output from this is:

```
<class 'dict'>
<class 'dict'>
<class 'dict'>
```

```
<class 'dict'>
<class 'dict'>
<class 'dict'>
<class 'dict'>
```

This is useful information because it tells you that each of the “people” (which JSON we’ve abbreviated p in that code) in the list is a Python dictionary. So within the loop, you can isolate each value by its key. For example, take a look at this code:

```
for p in people:
    print(p['Full Name'], p['Birth Year'], p['Date Joined'], p['Is Active'],
          p['Balance'])
```

Running this code displays all the data in the JSON file, as in the following. Those data came from the Excel spreadsheet shown back in Figure 2-1.

```
Angst, Annie 1982 40654 True 390
Bonafas, Barry 1973 40696 False -123 45
Schadenfreude, Sandy 2004 37685 True 0
Waltzschmerz, Wanda 1955 34448 False 99999.99
Malone, Mindy 2006 38477 True 454.01
O'Possum, Ollie 1987 33636 True -10866
Pusillanimity, Pamela 1973 39606 True 12345.67
```

## Converting an Excel date to a JSON date

You may be thinking “Hey, waitaminit . . . what’s with those 40554, 40950, 37683 numbers in the Date Joined column?” Well, those are serial dates, but you can certainly convert them to Python dates. You’ll need to import the xlrd (Excel reader) and datetime modules. Then, to convert that integer in the p['Date Joined'] column to a Python date, use this code:

```
y, m, d, h, i, s = xlrd.xldate_as_tuple(p['Date Joined'], 0)
joined = dt.date(y, m, d)
```

To display this date in a familiar format, you can use an f-string like this:

```
print(f"{joined:%m/%d/%Y}")
```

Here is all the code, including the necessary imports at the top of the file:

```
import json, xlrd
import datetime as dt
# This is the Excel data (no keys)
filename = 'people_from_excel.json'

# Open the file (standard file open stuff)
with open(filename, 'r', encoding='utf-8', newline='') as f:
    # Load the whole json file into an object named people
    people = json.load(f)

# Dictionaries are in a list, loop through and display each dictionary.
for p in people:
    name=p['Full Name']
    byear = p['Birth Year']
    # Excel date pretty tricky, use xlrd module.
    y, m, d, h, i, s = xlrd.xldate_as_tuple(p['Date Joined'],0)
    joined = dt.date(y,m, d)
    balance = '$ '+f"{p['Balance']:.2f}"
    print(f"{name:<22} {byear} {joined:%m/%d/%Y} {balance:>12}")
```

Here is the output of this code, which you can see, is fairly neatly formatted and looks more like the original Excel data than the JSON data. If you need to display the data in dd/mm/yyyy format just changes the pattern in the last line to %d/%m/%Y.

| Name | Year | Date | Amount |
|---|---|---|---|
| Angst, Annie | 1982 | 01/11/2011 | $300.00 |
| Bonafas, Barry | 1973 | 02/11/2012 | $-123.45 |
| Schadenfreude, Sandy | 2004 | 03/03/2003 | $ 0.00 |
| Waltzschmerz, Wanda | 1995 | 04/24/1994 | $999,999.99 |
| Malone, Mindy | 2006 | 05/05/2005 | $454.01 |
| O'Possum, Ollie | 1987 | 07/27/1997 | $-1,000.00 |
| Pusillanimity, Pamela | 1979 | 09/08/2008 | $12,345.67 |

## Looping through a keyed JSON file

Opening and loading a keyed JSON file is the same as opening a non-keyed file. However, after it’s loaded, the data tends to be a single dictionary rather than a list of dictionaries. For example, here is the code to open and load the data we exported from Firebase (the original is shown back in Figure 3-4). This data contains hit counts for pages on a website, including the page name, the number of hits to date, the last referred (the last page that sent someone to that page), and the date and time of the last visit. As you can see, the code for opening and loading the JSON data is basically the same. The JSON data loads to an object we named hits:

```
import json
import datetime as dt
# This is the Firebase JSON data (keyed).
filename = 'firebase_hitcounts.json'

# Open the file (standard file open stuff)
with open(filename, 'r', encoding='utf-8', newline='') as f:
    # Load the whole JSON file into an object named people
    hits = json.load(f)

print(type(hits))
```

When you run this code, the last line displays the data type of the hits object, into which the JSON data was loaded, as <class 'dict'>. This tells you that the hits object is one large dictionary rather than a list of individual dictionaries. You can loop through this dictionary using a simple loop like we did for the non-keyed JSON file, like this:

```
for p in hits:
    print(p)
```

The result of this, however, is that you don’t see much data. In fact, all you see is the key for each sub-dictionary contained within the larger hits dictionary:

```
-LAOqyXzrrlwP6qCX9W2M
-LAOqzDxgpm4P4rJhQX0S
-LAOxcw11oJZuQcvcJyLO
-LAOs2wVbJwabJwukXtSt
-LAOW9ja_fux02bWtS1IX
-LAQ7SfQpqkN0Ndm0C0
-LAQrS3a1w0rFu0Nw6P0
-L10lP7w7nu3UqjQMR
-L12DNwZmvt-c7z2er-
```

This is not an error or a problem. It’s just how it works with nested dictionaries. But don’t worry, it’s pretty easy to get to the data inside each dictionary. You can, for instance, use two looping variables, which we’ll call k (for key) and v (for value), to loop through hits.items(), like this:

```
for k, v in hits.items():
    print(k, v)
```

This gives you a different view where you see each key followed by the dictionary for that key enclosed in curly braces (the curly braces tell you that the data inside is in a dictionary). Figure 2-5 shows the output from this.

The values for each sub-dictionary are in the v object of this loop. If you want to access individual items of data, use v followed by a pair of square brackets with the key name (for the field) inside. For example, v['count'] contains whatever

is stored as the count: in a given row. Take a look at this code in which we don't even bother with displaying the key:

```
for k, v in hits.items():
    # Store items in variables.
    key = k
    hits = v['count']
    last_visit=v['lastvisit']
    page = v['page']
    came_from=v['lastreferrer']
    print(f"{hits} {last_visit} {page:<28} {came_from}")
```

![](img/dcee1ad8be3cf272156328b546ca6285_329_0.png)

The output from this is the data from each dictionary, formatted in a way that's a little easier to read, as shown in Figure 2-6.

| 999 | 1446310870.0 | /reg/download.html | https://... |
| 3382 | 154531098185 | /hits_cas/index.html | https://... |
| 3700 | 1545209814800 | /hits_cas/code/dickles | https://... |
| 1204 | 1545209814800 | /hits_cas/code/dickles | https://... |
| 1356 | 1544674827770 | /javascript/code/quckies | https://... |
| 1387 | 1543303505507 | /hits_cas/code/quckies | https://... |
| 1492 | 1545250900809 | /datascience/cheatsheets | https://... |

You may notice we've run into another weird situation with the lastvisit column. The date appears in the format 545316328750 rather than the more familiar mm/dd/yyyy format. This time we can't blame Excel because these dates were never in Excel. What you're seeing here is the Firebase timestamp of when the data item was last written to the database. This date is expressed as a UTC date, including the time down to the nanosecond. This is why the number is so long. Obviously, if you need people to be able to understand these dates, you need to translate them to Python dates, as we discuss next.
