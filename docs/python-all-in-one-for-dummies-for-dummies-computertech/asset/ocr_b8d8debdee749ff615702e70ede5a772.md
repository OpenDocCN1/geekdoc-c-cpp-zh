an Excel worksheet. Figure 2-2 shows the same data converted to JSON format. Each row of data in the Excel sheet has simply been converted to a dictionary of key/value pairs in the JSON file. And there are, of course, lots of curly braces to indicate that it's dictionary data.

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

```
3 people_from_excel.json W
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

That's one way to do a JSON file. You can also do a keyed JSON file where each chunk of data has a single key the uniquely identifies it (no other dictionary in the same file can have the same key). The key can be a number or some text; it doesn't really matter which, so long as it's unique to each item. When you're downloading JSON files created by someone else, it's not unusual for the file to be keyed. For example, on Alan's personal website he uses a free Google Firebase Realtime Database to count hits per page and other information about each page. This Realtime Database stores the data as shown in Figure 2-3. Those weird things that look like -LA0qOx0gkp4jhnjQXS are all keys that the Firebase generates automatically for each item of data, to guarantee uniqueness. The + sign next to each key allows you to expand and collapse the information under each key.