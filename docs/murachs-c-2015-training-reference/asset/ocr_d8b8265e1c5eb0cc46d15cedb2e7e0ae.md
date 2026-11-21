# The syntax for retrieving a value from a list

```
listName[index]
```

# Code that creates a list that holds decimal values

```
List<decimal> salesTotals = new List<decimal>
{ 3275.68m, 4398.55m, 5289.75m, 1933.98m };
```

# Code that retrieves the first value from the list

```
decimal sales1 = salesTotals[0]; // sales1 = 3275.68
```

# Code that inserts and removes an element from the list

```
salesTotals.Insert(0, 2745.73m); // insert a new first element
sales1 = salesTotals[0]; // sales1 = 2745.73
decimal sales2 = salesTotals[1]; // sales2 = 3275.68
salesTotals.RemoveAt(1); // remove the second element
sales2 = salesTotals[1]; // sales2 = 4398.55
```

# Code that displays the list in a message box

```
string salesTotalsString = "";
foreach (decimal d in salesTotals)
    salesTotalsString += d.ToString() + "\n";
MessageBox.Show(salesTotalsString, "Sales Totals");
```

![](bbox=[0.146, 0.445, 0.285, 0.585])

# Code that checks for an element in the list and removes it if it exists

```
decimal x = 2745.73m;
if (salesTotals.Contains(x))
    salesTotals.Remove(x);
```

# Code that sorts and searches the list

```
salesTotals.Sort();
int sales2Index = salesTotals.BinarySearch(sales2);
```

# A message box that displays the results of the sort and search operation

![](bbox=[0.146, 0.77, 0.285, 0.92])