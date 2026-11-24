second-to-last row contains only a bunch of commas. (In a CSV file, if a cell is missing its data, you put the comma that ends the cell with nothing to its left.) The Balance column has dollar signs and commas in the numbers, which don't work with the Python float data type. We talk about how to deal with all these issues in the sections to follow.

Although you could work with CSV files using just what you've learned so far, the task will be a lot quicker and easier if you use the csv module, which you already have. To use it, just put this near the top of your program:

```
import csv
```

Remember, this line of code doesn't bring in a CSV file. It brings in the prewritten code that makes it easier for you to work with CSV files in your own Python code.

# Opening a CSV file

Opening a CSV file is no different from opening any other file. Just remember that if the file contains special characters, you need to include encoding='utf-8' to avoid an error message. Optionally, when importing data, you probably don't want to read in the newline character at the end of each row, so you can add newline='' to the open() statement. Here is how you might comment and code this, except you'd replace sample.csv with the path to the CSV file you want to open:

```
# Open CSV file with UTF-8 encoding, don't read in newline characters.
with open('sample.csv', encoding='utf-8', newline='') as f:
```

To loop through a CSV file, you can use the built-in reader() function, which returns an object that can iterate through rows. Again, the syntax is simple:

```
reader = csv.reader(f)
```

Replace f with the name you used at the end of your open statement (without the colon at the very end).

Optionally, you can also count rows as you go. Just put everything to the right of = in enumerate(), as shown in the following (where we've also added a comment above the code):

```
# Create a CSV row counter and row reader.
reader = enumerate(csv.reader(f))
```