A dictionary value may also consist of several different keys, each representing a piece of data. In other words, the value can be a dictionary with keys, too. For example, rather than have a row for each item with a unique key, you might make each employee their own little dictionary. Then you can assign a key name to each unit of information. The dictionary for htanka, then, might look like Figure 4-3.

![](bbox=[0.13, 0.21, 0.62, 0.29])

The dictionary for another employee might have all the same key names, full_name, year_hired, dependents, and has_company_cell, but a different value for each of those keys, as shown in Figure 4-4.

![](bbox=[0.13, 0.41, 0.62, 0.49])

Each dictionary entry having multiple keys is common in Python, because the language makes it easy to isolate the specific item of data you want using the key in square brackets, like a subscript, as in the following:

```
ppatel['full_name'] = 'Priya Patel'
ppatel['year_hired'] = 2015
ppatel['dependents'] = 1
ppatel['has_company_cell'] = True
```

The key name is more descriptive than using an index based on position, as you can see in the following example.

```
ppatel[0] = 'Priya Patel'
ppatel[1] = 2015
ppatel[2] = 1
ppatel[3] = True
```