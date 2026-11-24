
## Chapter 2
### Juggling JSON Data

JSON (JavaScript Object Notation) is a common marshalling format for object-oriented data. That term, *marshalling format*, generally means a format used to send the data from one computer to another. However, some databases, such as the free Realtime Database at Google’s Firebase, actually store the data in JSON format as well. The name *JavaScript* at the front sometimes throws people off a bit, especially when you’re using Python, not JavaScript, to write your code. But don’t worry about that. The format just got its start in the JavaScript world. It’s now a widely known general purpose format used with all kinds of computers and programming languages.

In this chapter you learn exactly what JSON is, as well as how to export and import data to and from JSON. If you find that all the buzzwords surrounding JSON make you uncomfortable, don’t worry. We’ll get through all the jargon first. As you’ll see, JSON data is formatted almost the same way as Python data dictionaries. So there won’t be a huge amount of new stuff to learn. Also, you already have the free Python JSON module, which makes it even easier to work with JSON data.

### Organizing JSON Data

JSON data is roughly the equivalent of a data dictionary in Python, which makes JSON files fairly easy to work with. It’s probably easiest to understand when it’s compared to tabular data. For instance, Figure 2-1 shows some tabular data in an Excel worksheet. Figure 2-2 shows the same data converted to JSON format. Each row of data in the Excel sheet has simply been converted to a dictionary of key/value pairs in the JSON file. And there are, of course, lots of curly braces to indicate that it's dictionary data.

| Full Name | Birth Year | Date Joined | Is Active | Balance |
| :--- | :--- | :--- | :--- | :--- |
| Angeli, Annie | 1982 | 1/11/2011 | TRUE | $300.00 |
| Schraufnagel, Barry | 1973 | 2/11/2012 | FALSE | -$123.45 |
| Schadenfreude, Sandy | 2004 | 3/1/2003 | TRUE | 50.00 |
| Wellschwert, Wanda | 1905 | 4/24/1994 | FALSE | $999999.99 |
| Ladoucette, Mandy | 2008 | 5/5/2005 | TRUE | $544.01 |
| Plutonium, Orrie | 1997 | 7/7/1977 | TRUE | -$1,000.00 |
| Pussillanimity, Pamela | 1979 | 8/12/2008 | TRUE | $12,345.67 |

FIGURE 2-1: Some data in an Excel spreadsheet.

```json
people_from_excel.json
1 {
2   "Full Name": "Angeli, Annie",
3   "Birth Year": 1982,
4   "Date Joined": "1/11/2011",
5   "Is Active": true,
6   "Balance": 300
7 },
8
9   "Full Name": "Schraufnagel, Barry",
10  "Birth Year": 1973,
11  "Date Joined": "2/11/2012",
12  "Is Active": false,
13  "Balance": -123.45
14 },
15
16  "Full Name": "Schadenfreude, Sandy",
17  "Birth Year": 2004,
18  "Date Joined": "3/1/2003",
19  "Is Active": true,
20  "Balance": 50
21 },
22
23  "Full Name": "Wellschwert, Wanda",
24  "Birth Year": 1905,
25  "Date Joined": "4/24/1994",
26  "Is Active": false,
27  "Balance": 999999.99
28 },
29
30  "Full Name": "Ladoucette, Mandy",
31  "Birth Year": 2008,
32  "Date Joined": "5/5/2005",
33  "Is Active": true,
34  "Balance": 544.01
35 },
36
37  "Full Name": "Plutonium, Orrie",
38  "Birth Year": 1997,
39  "Date Joined": "7/7/1977",
40  "Is Active": true,
41  "Balance": -1000.00
42 },
43
44  "Full Name": "Pussillanimity, Pamela",
45  "Birth Year": 1979,
46  "Date Joined": "8/12/2008",
47  "Is Active": true,
48  "Balance": 12345.67
49 }
```

FIGURE 2-2: Excel spreadsheet data converted to JSON format.

That's one way to do a JSON file. You can also do a keyed JSON file where each chunk of data has a single key that uniquely identifies it (no other dictionary in the same file can have the same key). The key can be a number or some text; it doesn't really matter which, so long as it's unique to each item. When you're downloading JSON files created by someone else, it's not unusual for the file to be keyed. For example, on Alan's personal website he uses a free Google Firebase Realtime Database to count hits per page and other information about each page. This Realtime Database stores the data as shown in Figure 2-3. Those weird things that look like -LA0qOx0gkp4jhnjQXS are all keys that the Firebase generates automatically for each item of data, to guarantee uniqueness. The + sign next to each key allows you to expand and collapse the information under each key.

### CONVERTING EXCEL TO JSON

In case you're wondering, to convert that sample Excel spreadsheet to JSON, set your browser to www.convertcsv.com/csv--to--json.htm and follow these steps:

- 1. In Step 1, open the Choose File tab, set the Encoding to UTF-8, click the Browse button, select your Excel file, and click Open.
- 2. In Step 2, make sure the First Row is Column Names option is checked and set Skip # of Lines to 1 to skip the column headings row.
- 3. In Step 5, click the CSV to JSON button.
- 4. Next to Save Your Result, type a filename then click the Download Result button.

The file should end up in your Downloads folder (or to whatever location you normally download) with a .json extension. It's a plain text file so you can open it with any text editor, or a code editor like VS Code. The converter automatically skips empty rows in Excel files, so your JSON file won't contain any data for empty rows in a spreadsheet. If you often work with Excel, CSV, JSON, and similar types of data, you may want to spend some time exploring the many tools and capabilities of that http://www.convertcsv.com/ website.

![](img/dcee1ad8be3cf272156328b546ca6285_322_0.png)

As you can see in the image, Firebase also has an Export JSON option that downloads the data to a JSON file to your computer. We did this. Figure 2-4 shows how the data looks in that downloaded file. You can tell that one is a keyed JSON file because each chunk of data is preceded by a unique key, like -LA0qAyxxiPw6vgPXBMZ followed by a colon. You can work with both keyed and un-keyed JSON files in Python.

```json
{
  "logins/userId/9494": {
    "dateJoined": 6355,
    "email": "jimb@example.com",
    "lastVisit": 1451602800,
    "location": {"city": "Boulder", "state": "CO", "zip": 80302},
    "name": {"first": "Jim", "last": "Example"},
    "tags": ["python", "firebase"]
  },
  ...
}
```

FIGURE 2-4: Google Firebase Realtime Database data exported to keyed JSON file.

Some readers may have noticed that the Date Joined field in the JSON file doesn't look like a normal mm/dd/yyyy date. The lastvisit field from the Firebase database is a datetime, even though it doesn't look like a date or time. But don't worry about that. You'll learn how to convert those odd-looking serial dates (as they're called) to human readable format later in this chapter.

### Understanding Serialization

When it comes to JSON, the first buzzword you have to learn is serialization. Serialization is the process of converting an object (like a Python dictionary) into a stream of bytes (characters) that can be sent across a wire, stored in a file or database, or stored in memory. The main purpose is to save all the information contained within an object in a way that can easily be retrieved on any other computer. The process of converting back to an object is called deserialization. To keep things simple you may just consider using these definitions:

- >> Serialize: Convert an object to a string.
- >> Deserialize: Convert a string to an object.

The Python standard library includes a json module that helps you work with JSON files. Because it's part of the standard library, you just have to put import json near the top of your code to access its capabilities. The four main methods for serializing and deserializing json are summarized in Table 2-1.

### TABLE 2-1 Python JSON Methods for Serializing and Deserializing JSON Data

| Method | Purpose |
|---|---|
| json.dump() | Write (serialize) Python data to a JSON file (or stream). |
| json.dumps() | Write (serialize) a Python object to a JSON string. |
| json.load() | Load (deserialize) JSON from a file or similar object. |
| json.loads() | Load (deserialize) JSON data from a string. |

Data types in JSON are somewhat similar to data types in Python, but they're not exactly the same. Table 2-2 lists how data types are converted between the two languages when serializing and deserializing.

### TABLE 2-2 Python and JSON Data Conversions

| Python | JSON |
|---|---|
| dict | object |
| list, tuple | array |
| str | string |
| int and float | number |
| True | true |
| False | false |
| None | null |

### Loading Data from JSON Files

To load data from JSON files, make sure you import json near the top of the code. Then you can use a regular file open() method to open the file. As with other kinds of files, you can add encoding = "utf-8" if you think there are any foreign
