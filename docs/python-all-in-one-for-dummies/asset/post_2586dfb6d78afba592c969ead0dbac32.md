
date and time of the last visit. As you can see, the code for opening and loading the JSON data is basically the same as before. The JSON data loads to an object we named hits:

```python
import json
import datetime as dt
# This is the Firebase JSON data (keyed).
filename = 'firebase_hitcounts.json'
# Open the file, standard file open stuff.
with open(filename, 'r', encoding='utf-8', newline='') as f:
    # Load the whole file into an object named people
    hits = json.load(f)
print(type(hits))
```

When you run this code, the last line displays the data type of the hits object, into which the JSON data was loaded, as <class 'dict'>. This tells you that the hits object is a dictionary of dictionaries rather than a list of individual dictionaries. You can loop through this dictionary using a simple loop as we did for the unkeyed JSON file:

```python
for p in hits:
    print(p)
```

The result, however, is that you don't see much data. All you see is the key for each subdictionary contained in the larger hits dictionary:

```
-LAQOyAxixh-Pw6pQXBMZ
-LAQOxgqk4h4jJnJXS
-LAQwrC1iZQwUvCayLO
-LAQs2nsVwXbAwUxxE
-LAQw5j-jfuQaG8WlSX
-LAQ7ShdqPgQABdNmS0
-LAQsQbvqVpJ0JwUehP
-L10F2WxM7OlqYGRwH
-L12DPAwxnV1-cx7Zw-
```

This output is not an error or a problem. It's just how nested dictionaries work. But don't worry, it's easy to get to the data inside each dictionary. For instance, you can use two looping variables, which we'll call k (for key) and v (for value), to loop through hits.items():

```python
for k, v in hits.items():
    print(k, v)
```

Using two looping variables gives you a different view in which you see each key followed by the dictionary for that key enclosed in curly braces, as shown in Figure 2–5. (The curly braces tell you that the data inside is in a dictionary.)

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_325_0.png)

The values for each subdictionary are in the v object of this loop. If you want to access individual items of data, use v followed by a pair of square brackets with the key name (for the field) inside. For example, v['count'] contains whatever is stored as the count: in a given row. Take a look at this code, which displays the data but not the key:

```python
for k, v in hits.items():
    # Store items in variables.
    key = k
    hits = v['count']
    last_visit = v['last_visit']
    page = v['page']
    came_from = v['lastreferrer']
    print(f'{hits} {last_visit} {page:<28} {came_from}')
```

The output is the data from each dictionary, formatted in a way that's a little easier to read, as shown in Figure 2–6.

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_325_1.png)

You may have noticed that we've run into another weird situation with the lastvisit column. The date appears in the format 545316328750 rather than the more familiar mm/dd/yyyy format. This time we can't blame Excel because these dates were never in Excel. What you're seeing is the Firebase timestamp of when the data item was last written to the database. This date is expressed as a UTC date, including the time down to the nanosecond, which is why the number is so long. Obviously, if people are to understand these dates, you should translate them to Python dates, as we discuss next.

## Converting Firebase timestamps to Python dates

As always, the first thing you need to do when working with dates and times in a Python app is to make sure you've imported the datetime module, which we usually do by using the code import datetime as dt, in which the dt is an optional alias (a nickname that's easier to type than the full name).

Because the Firebase datetime is UTC-based, we know that we can use the datetime.utcfromtimestamp() method to convert that date to Python time. But there's a catch. If you follow the documentation, you'd expect the following to work:

```python
last_visit = dt.datetime.utcfromtimestamp(v['last_visit'])
```

However, apparently that nanosecond resolution we mentioned in the preceding section is a bit much in Windows, and this code raises an OS Error exception. Fortunately, an easy workaround exists. Dividing that lastvisit number by 1,000 trims the last few digits, which gets the number into a lower-resolution datetime that Windows can stomach. All we really care about in this application is the date of the last visit; we don't care about the time. So you can grab just the date and get past the error by writing the code like this:

```python
last_visit = dt.datetime.utcfromtimestamp(v['last_visit'] / 1000).date()
```

You end up with a simple Python date in the last_visit variable, so you can use a standard f-string to format the date however you like. For example, use the following in your f-string to display the last_visit date:

```python
{last_visit:%m/%d/%Y}
```

The dates will be in mm/dd/yyyy format in the output, like this:

```
12/20/2018
12/19/2018
12/17/2018
12/20/2018
11/30/2018
12/16/2018
12/20/2018
12/20/2018
12/19/2018
```

## Loading unkeyed JSON from a Python string

The load() method used in the previous examples loaded the JSON data from a file. However, because JSON data is always delivered in a text file, you can copy and paste the entire thing into a Python string. Typically, you give the string a variable name and set it equal to some triple-quoted string (like a Python docstring) that starts and ends with triple quotation marks. Put all the JSON data inside the triple quotation marks as in the following code. To keep the code short, we’ve included data for only a few people, but at least you can see how the data is structured:

```python
import json

# Here the JSON data is in a big string named json_string.
# It starts with the first triple quotation marks and extends
# down to the last triple quotation marks.
json_string = """
{
    "people": [
        {
            "Full Name": "Angst, Annie",
            "Birth Year": 1982,
            "Date Joined": "01/11/2011",
            "Is Active": true,
            "Balance": 300
        },
        {
            "Full Name": "Schadenfreude, Sandy",
            "Birth Year": 2004,
            "Date Joined": "03/03/2003",
            "Is Active": true,
            "Balance": 0
        }
    ]
}
"""
```

Seeing all the data from within your code like this might be nice, but there is one big disadvantage: You can’t loop through a string to get to individual items of data. If you want to do loop through, you need to load the JSON data from the string into an object. To do this, use `json.loads()` (where the `s` in `loads` is short for `from string`), as in the following code. That `peep_data` is a name we made up to differentiate the loaded JSON data from the data in the string:

```python
# Load JSON data from the big json_string string.
peep_data = json.loads(json_string)
```

Now that you have an object (`peep_data`), you can loop through and work with the code one bit at a time, like this:

```python
# Now you can loop through the peep_data collection.
for p in peep_data["people"]:
    print(p["Full Name"], p["Birth Year"], p["Date Joined"],
          p["Is Active"], p["Balance"])
```

FIGURE 2-7: Output from showing one value at a time from a dictionary (see bottom of image).

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_328_0.png)

## Loading keyed JSON data from a Python string

You can store not only unkeyed data but also keyed data in a Python string. In the following example, we use json_string as the variable name again, but the data inside the string is structured differently. The first item has a key of 1 and the second item has a key of 2. But again, the code uses json.loads(json_string) to load this data from the string into a JSON object:

```python
import json
# Here the JSON data is in a big string named json_string.
# It starts with the first triple quotation marks and extends
# down to the last triple quotation marks.
json_string = """
{
    "1": {
        "count": 9061,
        "lastreferer": "https://difference-engine.com/Courses/tnl-5-1118/",
        "lastvisit": "12/28/2018",
        "page": "/etg/downloadpdf.html"
    },
    "2": {
        "count": 3342,
        "lastreferer": "https://alamsiemson.me/",
        "lastvisit": "12/19/2018",
        "page": "/html/css/index.html"
    }
}
"""
# Load JSON data from the big json_string string.
hits_data = json.loads(json_string)

# Now you can loop through the hits_data collection.
for k, v in hits_data.items():
    print(f"{k}. {v['count']} – {v['page']}")
```

The loop at the end uses two variables named k and v to loop through hits_data.items(), which is the standard syntax for looping through a dictionary of dictionaries. The loop prints the key, hit count, and page name from each item, in the format shown in the following code:

```
1. 9061 – /etg/downloadpdf.html
2. 3342 – /html/css/index.html
```
