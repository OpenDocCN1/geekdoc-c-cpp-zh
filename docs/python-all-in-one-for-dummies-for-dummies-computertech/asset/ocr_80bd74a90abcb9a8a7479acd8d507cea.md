```
except ValueError:
    return None

# Convert any string to Boolean, False if no value.
def boolan(any):
    return bool(any)

# Convert string to float, or to zero if no value.
def floatnum(any):
    s_balance = (any.replace('$', '').replace(',', '')).strip()
    return float(s_balance or 0.0)

# Create an empty dictionary of people.
people = []

# Open CSV file with UTF-8 encoding, don't read in newline characters.
with open('sample.csv', encoding='utf-8', newline='') as f:

    # Set up a csv reader with a counter.
    reader = enumerate(csv.reader(f))

    # Skip the first row, which is column names.
    f.readline()

    # Loop through remaining rows one at a time, i is counter, row is
    # entire row.
    for i, row in reader:

        # From each data row in the CSV file, create a Person object with
        # unique id
        # and appropriate data types, add to people dictionary.
        newdict = dict({'first_name': fname[row[0]], 'last_name': lname[row[0]],
                        'birth_year': integer(row[1]), \
                        'date_joined': date(row[2]), 'is_active': boolan(row[3]),
                        'balance': floatnum(row[4])})

        people[id] = newdict

# When above loop is done, show all objects in the people list.
for person in people.keys():
    id = person
    print(id, people[person]['first_name'], \
          people[person]['last_name'], \
          people[person]['birth_year'], \
          people[person]['date_joined'], \
          people[person]['is_active'], \
          people[person]['balance'])
```

CSV files are widely used because it's easy to export data from spreadsheets and database tables to this format. Getting data from those files can be tricky at times, but you'll find Python's csv module a big help. It takes care of many of the details, making it relatively easy to loop through one row at a time, and handles the data however you see fit within your Python app.

Similar to CSV for transporting and storing data in a simple textual format is JSON, which stands for JavaScript Object Notation. You learn all about JSON in the next chapter.