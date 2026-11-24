# Loading unkeyed JSON from a Python string

The load() method we used in the previous examples loaded the JSON data from a file. However, JSON data is always delivered in a text file, thus you can copy/paste the whole thing into a Python string. Typically you give the whole string a variable name and set it equal to some doctring that starts and ends with triple quotation marks. Put all the JSON data inside the triple quotation marks as in the following code. (To keep the code short, we’ve included data for only a couple of people, but at least you can see how the data is structured.)

```
import json
# Here the JSON data is in a big string named json_string.
# It starts and the first triple quotation marks and extends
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

Although it may be nice to be able to see all the data from within your code like that, there is one big disadvantage: You can’t loop through a string to get to individual items of data. If you want to loop through, you need to load the JSON data from the string into some kind of object. To do this, use json.loads() (where the s is short for from string), as in the following code. As usual, peep_data is just a name we made up to differentiate the loaded JSON data from the data in the string:

```
# Load JSON data from the big json_string string.
peep_data = json.loads(json_string)
```