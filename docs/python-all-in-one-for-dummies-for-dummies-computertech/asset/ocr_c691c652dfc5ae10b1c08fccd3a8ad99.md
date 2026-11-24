rows. The f.readline() reads the first row, which is just column heads, so that the for that follows starts on the second row. The i variable in the for loop is just the incrementing counter, and the row is the entire row of data from the CSV file:

```
# Open CSV file with UTF-8 encoding, don't read in newline characters.
with open('sample.csv', encoding='utf-8', newline='') as f:
    # Set up a csv reader with a counter.
    reader = enumerate(csv.reader(f))
    # Skip the first row, which is column names.
    f.readline()
    # Loop through remaining rows one at a time, i is counter, row is
    # entire row.
    for i, row in reader:
```

With each pass through the loop, this line creates a single Person object from the incrementing counter (i) and appends the data in the row. Notice how we've called upon the functions defined earlier in the code to do the data type conversions. This makes this code more compact and a little easier to read and work with:

```
# From each data row in the CSV file, create a Person object with unique id
and appropriate data types, add to people list.
people.append(Person(i, fname[row[0]], lname[row[0]], integer[row[1]],
date[row[2]], boolean[row[3]], floatnum[row[4]]))
```

When the loop is complete, the next code simply displays each object on the screen to verify that the code worked correctly:

```
# When above loop is done, show all objects in the people list.
for p in people:
    print(p.id, p.first_name, p.last_name, p.birth_year, p.date_joined,
    p.is_active, p.balance)
```

Figure 1-12 shows the output from running this program. Of course, subsequent code in the program can do anything you need to do with each object; the printing is just there to test and verify that it worked.

# Importing CSV to Python dictionaries

If you prefer to store each row of data from the CSV file in its own dictionary, you can use code that's similar to the preceding code for creating objects. You don't need the class definition code, because you won't be creating objects here. Instead of creating a people list, you can create an empty people dictionary to hold all the individual "person" dictionaries, like this:

```
# Create an empty dictionary of people.
people = {}
```