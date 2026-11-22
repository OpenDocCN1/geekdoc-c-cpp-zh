# Checking for Duplicates

It's not uncommon for data rows to become duplicated by accident. This can happen during the initial creation of a dataset, in later edits, or during data transfers and transformations. You should remove this redundant data before you begin an analysis because it takes up memory, slows processing speeds, and distorts statistics due to the overweighting of the duplicate values.

Fortunately, pandas comes with the `duplicated()` method for finding duplicate rows. In the new cell, enter the following and then press CTRL-ENTER:

```
# Check for duplicate rows:
duplicate_rows = df[df.duplicated(keep=False)]
print("Number of duplicate rows = {len(duplicate_rows)}'")
```

You should get the following output, as there are no duplicate rows:

```
Number of duplicate rows = 0
```

Had there been any duplicates in the dataset, we could have removed them using the `drop_duplicates()` method, like so:

```
df.drop_duplicates(inplace=True)
```

You can also look across specific columns for duplicate values. At the bottom of the current cell, enter the following and execute it by pressing SHIFT-ENTER:

```
# Check for duplicates across specified columns:
df[df.duplicated(['bill_length_mm', 'bill_depth_mm', 'flipper_length_mm', 'body_mass_g'])]
```

Note that the inner square brackets define a Python list with column names, whereas the outer brackets represent "selection brackets" used to select data from a pandas DataFrame. We specified four of the seven columns, producing the output in Figure 20-6.

| | species | Island | bill_length_mm | bill_depth_mm | flipper_length_mm | body_mass_g | gender |
|---|---|---|---|---|---|---|---|
| 339 | Gentoo | Biscoe | NaN | NaN | NaN | NaN | NaN |

Figure 20-6: Row with duplicate values across the four columns with the float data type

As you'll see in a moment, row 339 is a duplicate of row 3 (for the four columns specified). But even though there are duplicate values here, they're not the kind that we need to treat as duplicates. Instead, they represent missing values, which we'll cover in the next section.

# Handling Missing Values

The duplicate values in Figure 20-6 are represented by the Not a Number (NaN) value. This is a special floating-point value recognized by all systems that use the standard IEEE floating-point representation. For computational