```
In [109]: iris.params.groupby[0] = 'species'
```

```
In [110]: iris.params.groupby[1] = 'sepal_length'
```

```
In [111]: iris
Out[111]: CASTable('data.iris', caslib='casuser',
   groupby=['species', 'sepal_length'],
   where='sepal_length > 6.8 and
   species = "virginica"')
```

Retrieving parameter values and deleting them also work with Python's attribute syntax.

```
In [112]: iris.params.groupby
Out[112]: {0: 'length_factor', 1: 'width_factor'}
```

```
In [113]: del iris.params.groupby
```

```
In [114]: del iris.params.where
```

```
In [115]: iris
Out[115]: CASTable('data.iris', caslib='casuser')
```

You might notice that the groupby parameter is displayed as a dictionary. That is simply because when you add keys of an ordered list individually like we did in the previous example, the underlying structure ends up being a dictionary. When the parameters are passed to CAS, they are converted to an ordered list automatically. So, dictionaries with integer keys are equivalent to lists as far as SWAT is concerned.

Parameters can also be set directly on the CASTable object rather than on the params level. You must be more careful with this form because the chance of name collisions is much greater with other methods and attributes on the CASTable object.

```
In [116]: iris
Out[116]: CASTable('data.iris', caslib='casuser')
```

```
In [117]: iris.groupby = ['species']
```

```
In [118]: iris.where = '''sep\_length > 6.8 and
......: species = "virginica"'''
```