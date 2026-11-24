Figure 1-12 shows the output from running this program. Of course, subsequent code in the program can do anything you need to do with each object; the printing is there to test and verify that the program worked.

```
34 # Create an empty list of people.
35 #
36 # Define a class where each person is an object.
37 #
38 class Person:
39     def __init__(self, id, first_name, last_name, birthday, data_joined, is_active, balance):
40         self.id = id
41         self.first_name = first_name
42         self.last_name = last_name
43         self.birthday = birthday
44         self.data_joined = data_joined
45         self.is_active = is_active
46         self.balance = balance
47
48 # Open file with comma-separated values, don't use in mode characters.
49 with open('people.csv', encoding='utf-8') as fin:
50
51     # Read in a CSV reader with a comma.
52     reader = csv.reader(fin, delimiter=',')
53
54     # Skip the first row, which is column names.
55     next(reader)
56
57     # Loop through remaining rows one at a time. i is count, row is entire row.
58     for i, row in enumerate(reader):
59
60         # Create a Person object from the data in this row.
61         # For each row of data in the CSV file, create a Person object with unique id and appropriate data types, add to people list.
62         people.append(Person(i, row[0], row[1], datetime.strptime(row[2], '%Y-%m-%d').date(), datetime.strptime(row[3], '%Y-%m-%d').date(), bool(row[4]), float(row[5])))
63
64 # Above loop is done, show all objects in the people list.
65 for p in people:
66     print(p.first_name, p.last_name, p.birthday, p.data_joined, p.is_active, p.balance)

PROGRESS DISCOURSE TERMINAL
avila augusta 1980-01-01 2018-01-00 True 0.0
barbara jean 2001-01-01 2018-01-00 True 0.0
Daniel Schwartzfisher 2004-02-03 40.0
Eleanor Rigby 1940-01-01 2018-01-00 True 0.0
Frank Zappa 1940-12-21 2018-01-00 True 0.0
Mindy Pollock 1980-08-08 2018-01-00 True 0.0
Nora Falco 1970-01-01 2018-01-00 True 0.0
Wilhelm Tellschweitzer 1970-06-06 2018-01-00 True 1294.67
```

FIGURE 1-12 Reading a CSV file into a list of objects.

# Importing CSV to Python dictionaries

If you prefer to store each row of data from the CSV file in its own dictionary, you can use code that’s similar to the preceding code for creating objects. You don’t need the class definition code, because you won’t be creating objects here. Instead of creating a people list, you can create an empty people dictionary to hold all the individual “person” dictionaries, like this:

```
* Create an empty dictionary of people.
people = {}
```

As far as the loop goes, again you can use an enumerator (i) to count rows, and you can also use this unique value as the key for each new dictionary you create. The line that starts with newdict = creates a dictionary with the data from one CSV file row, using the built-in Python dict() function. The next line assigns the value of i plus 1 to each newly created dictionary (to start the counting at 1 rather than 0):