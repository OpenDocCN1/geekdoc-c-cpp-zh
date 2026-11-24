![](bbox=[0.1, 0.08, 0.85, 0.32])

```
Then create a new list using replication (with the number of columns as the size) for each row in the table and append it to the list of rows:
```python
ROWS = 5
COLUMNS = 20
for i in range(ROWS) :
    row = [0] * COLUMNS
    table.append(row)
```
```

The result is a table that consists of 5 rows and 20 columns.

# 6.7.2 Accessing Elements

> Individual elements in a table are accessed by using two index values. medalCount = counts[3][1] table[1][j].

To access a particular element in the table, you need to specify two index values in separate brackets to select the row and column, respectively (see Figure 11): medalCount = counts[3][1]

```
To access all elements in a table, you use two nested loops. For example, the following loop prints all elements of counts:
```python
for i in range(COUNTRIES) :
    # Process the ith row.
    for j in range(MEDALS) :
        # Process the jth column in the ith row.
        print("%8d " % counts[i][j], end="")
print() # Start a new line at the end of the row.
```
```

![](bbox=[0.27, 0.76, 0.85, 0.93])