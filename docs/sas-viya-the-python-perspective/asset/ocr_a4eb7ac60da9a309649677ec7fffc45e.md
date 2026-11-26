```
In [69]: out.casTable.userinfo()
Out[69]:
[userInfo]

{'anonymous': False,
 'groups': ['users'],
 'hostAccount': True,
 'providedName': 'username',
 'providerName': 'Active Directory',
 'uniqueId': 'username',
 'userId': 'username'}

+ Elapsed: 0.000232s, mem: 0.0656mb
```

In addition to the action interface, you can also call many of the Pandas DataFrame methods and attributes. For example, rather than using the columninfo action to get column information, you can use the columns and dtypes attributes or the info method. We'll cover a few here. In the next chapter, we discuss the DataFrame compatibility features in more detail.

```
In [70]: out.casTable.columns
Out[70]: Index(['sepal_length', 'sepal_width',
           'petal_length',
           'petal_width', 'species'], dtype='object')
```

```
In [71]: out.casTable.dtypes
Out[71]:
sepal_length    double
sepal_width     double
petal_length    double
petal_width     double
species         varchar
dtype: object
```

```
In [72]: out.casTable.info()
CASTable('DATA.IRIS', caslib='CASUSER(username)')
Data columns (total 5 columns):
   N  Miss  Type
sepal_length 150 False double
sepal_width  150 False double
petal_length 150 False double
petal_width  150 False double
species      150 False varchar
```