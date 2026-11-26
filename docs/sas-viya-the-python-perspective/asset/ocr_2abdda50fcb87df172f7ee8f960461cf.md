NOTE: loadDataSource - Loads one or more data source interfaces
NOTE: update - Updates rows in a table

The printed notes describe all of the CAS action sets and the actions in those action sets. The help action also returns the action set and action information as a return value. The return values from all actions are in the form of CASResults objects, which are a subclass of the Python collections.OrderedDict class. To see a list of all of the keys, use the keys method just as you would with any Python dictionary. In this case, the keys correspond to the names of the CAS action sets.

```
In [4]: list(out.keys())
Out[4]:
['accessControl',
 'builtins',
 'configuration',
 'dataPreprocess',
 'dataStep',
 'percentile',
 'search',
 'session',
 'sessionProp',
 'simple',
 'table']
```

Printing the contents of the return value shows all of the top-level keys as sections. In the case of the help action, the information about each action set is returned in a table in each section. These tables are stored in the dictionary as Pandas DataFrames.

```
In [5]: out
Out[5]:
[accessControl]
```

| | name | descrip |
|---|---|---|
| 0 | assumeRole | Assumes a role |
| 1 | dropRole | Relinquishes a role |
| 2 | showRolesIn | Shows the currently active role |
| 3 | showRolesAllowed | Shows the roles that a user is a |