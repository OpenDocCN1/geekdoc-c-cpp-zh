
```
dict(name='height', label='Height',
	type='double'),
	dict(name='weight', label='Weight',
	type='double'),
	]

super(MyDMH, self).__init__(vars)

def getrow(self, row):
	try:
		return self.data[row]
	except IndexError:
		return
```

That's all there is to it. The __init__ constructor sets up the data source and the descriptions of the columns of data, and the getrow method returns the requested row of data. When there is no more data, the getrow method returns None. Note that the getrow method requests a row number rather than just the next row because if there is an error in sending a buffer of data, the same row could be requested repeatedly.

In this example, the data and the variable definitions are hardcoded, but you can use any available facilities to generate the data and the variable definitions, as necessary.

Now that we have a new data message handler to work with, let's try it out.

```
# Create an instance of the data message handler
In [83]: mydmh = MyDMH()
```

```
# Call addtable using the new data message handler
In [84]: conn.addtable(table='myclass', caslib='casuser',
	.....: **mydmh.args.addtable)
Out[84]:
[caslib]
'CASUSER(username)'
[tableName]
'MYCLASS'
```

```
[casTable]
CASTable('MYCLASS', caslib='CASUSER(username)')
```

```
+ Elapsed: 0.00909s, user: 0.002s, mem: 0.221mb
```

```
# Reality check the resulting table
```

```
In [85]: conn.columninfo(table=dict(name='myclass',
      ....:
                               caslib='casuser'))
Out[85]:
[ColumnInfo]
```

| Column | Label | ID | Type | RawLength | FormattedLength |
|---|---|---|---|---|---|
| name | Name | 1 | varchar | 7 | 7 |
| sex | Sex | 2 | varchar | 1 | 1 |
| age | Age | 3 | int32 | 4 | 12 |
| height | Height | 4 | double | 8 | 12 |
| weight | Weight | 5 | double | 8 | 12 |

```
+ Elapsed: 0.000739s, user: 0.001s, mem: 0.173mb
```

```
In [86]: conn.fetch(table=dict(name='myclass',
      ....:
                               caslib='casuser'), to=5)
Out[86]:
[Fetch]
```

Selected Rows from Table MYCLASS

| name | sex | age | height | weight |
|---|---|---|---|---|
| Alfred | M | 14.0 | 69.0 | 112.5 |
| Alice | F | 13.0 | 56.5 | 84.0 |
| Barbara | F | 13.0 | 65.3 | 98.0 |
| Carol | F | 14.0 | 62.8 | 102.5 |
| Henry | M | 14.0 | 63.5 | 102.5 |

```
+ Elapsed: 0.00355s, user: 0.004s, mem: 1.58mb
```

As you can see from the preceding output, the data has been uploaded and is of the specified types. Let's take a closer look at how to specify the variable definitions.

## Variable Definition Details

In the previous section, we created a custom data message handler that used hardcoded data and variable definitions. If you look at the documentation for the addtable action, you'll see that the variable definition section is slightly different. SWAT simplifies variable definitions somewhat since the buffer that is sent to CAS is also created by the SWAT client. The only required fields for the variable definitions in the vars parameter are name and type. The required field name specifies the name of the column, and type is the name of the CAS data type. Labels and SAS data formats for the columns can also be specified using the parameters label, format, and formattedlength. The remaining parameters in the addtable action should rarely be used.

## Adding Data Transformers

Sometimes the data that you are accessing needs to be converted to another form before it can be sent to CAS. This situation is common when dealing with dates and times that might be read in as character data, but they should be converted to the proper numeric value for CAS. You could do this step yourself while reading in the data, but there is also a feature in data message handlers that can do it for you “on the fly.” These are called data transformers.

Let’s use our custom data message handler from the previous section to demonstrate transformers. We’re going to add a column to the table called birthdate. The changes in the following code have been emphasized.

```
class MyDMH(dmh.CASDataMsgHandler):
    def __init__(self):
        self.data = [
            ('Alfred', 'M', 14, 69, 112.5, '1987-03-01'),
            ('Alice', 'F', 13, 56.5, 84, '1988-06-12'),
            ('Barbara', 'F', 13, 65.3, 98, '1988-12-13'),
            ('Carol', 'F', 14, 62.8, 102.5, '1987-04-17'),
            ('Henry', 'M', 14, 63.5, 102.5, '1987-01-30'),
        ]
vars = [
dict(name='name', label='Name',
type='varchar'),
dict(name='sex', label='Sex', type='varchar'),
dict(name='age', label='Age', type='int32'),
dict(name='height', label='Height',
type='double'),
dict(name='weight', label='Weight',
type='double'),
dict(name='birthdate', label='Birth Date',
type='date', format='DATE',
formattedlength=12),
]
super(MyDMH, self).__init__(vars)
def getrow(self, row):
    try:
        return self.data[row]
    except IndexError:
        return
```

If we tried to use this class without modifications, it would fail because the last column is defined as a numeric type, but the column's data is a character type. We need to be able to transform the character data to the correct numeric value before it gets sent to CAS. To do that, we can use a utility function from the datamsghandlers module: str2cas_date. The utility functions str2cas_datetime and str2cas_time are also available.

```
class MyDMH(dmh.CASDataMsgHandler):
    def __init__(self):
        self.data = [
            ('Alfred', 'M', 14, 69, 112.5, '1987-03-01'),
            ('Alice', 'F', 13, 56.5, 84, '1988-06-12'),
            ('Barbara', 'F', 13, 65.3, 98, '1988-12-13'),
            ('Carol', 'F', 14, 62.8, 102.5, '1987-04-17'),
            ('Henry', 'M', 14, 63.5, 102.5, '1987-01-30'),
        ]
```

```
vars = [
    dict(name='name', label='Name',
    type='varchar'),
    dict(name='sex', label='Sex', type='varchar'),
    dict(name='age', label='Age', type='int32'),
    dict(name='height', label='Height',
    type='double'),
    dict(name='weight', label='Weight',
    type='double'),
    dict(name='birthdate', label='Birth Date',
    type='date', format='DATE',
    formattedlength=12),
    ]
```

```
transformers = {
    'birthdate': dmh.str2cas_date,
}

super(MyDMH, self).__init__(vars,
transformers=transformers)
```

```
def getrow(self, row):
    try:
        return self.data[row]
    except IndexError:
        return
```

We can now use our custom data message handler to upload dates in the correct form.

```
In [87]: mydmh = MyDMH()
```

```
In [88]: conn.addtable(table='myclass', caslib='casuser',
    ...:     replace=True,
    ...:     **mydmh.args.addtable)
```

```
Out[88]:
[caslib]
'CASUSER(username)'
[tableName]
'MYCLASS'
[casTable]
CASTable('MYCLASS', caslib='CASUSER(username)')
+ Elapsed: 0.0232s, sys: 0.001s, mem: 0.254mb
```

```
In [89]: conn.columninfo(table=dict(name='myclass',
......:                             caslib='casuser'))
Out[89]:
[ColumnInfo]
```

| Column | Label | ID | Type | RawLength | FormattedLength |
|---|---|---|---|---|---|
| 0 | name | Name | 1 | varchar | 7 |
| 1 | sex | Sex | 2 | varchar | 1 |
| 2 | age | Age | 3 | int32 | 4 |
| 3 | height | Height | 4 | double | 8 |
| 4 | weight | Weight | 5 | double | 8 |
| 5 | birthdate | Birth Date | 6 | date | 4 | 12 |

| Format | NFL | NFD |
|---|---|---|
| 0 | 0 | 0 |
| 1 | 0 | 0 |
| 2 | 0 | 0 |
| 3 | 0 | 0 |
| 4 | 0 | 0 |
| 5 | DATE | 0 | 0 |

+ Elapsed: 0.00105s, mem: 0.172mb

```
In [90]: conn.fetch(table=dict(name='myclass',
caslib='casuser'),
......:             sastypes=False)
Out[90]:
[Fetch]
```

Selected Rows from Table MYCLASS

| name | sex | age | height | weight | birthdate |
|---|---|---|---|---|---|
| 0 | Alfred | M | 14 | 69.0 | 112.5 | 1987-03-01 |
| 1 | Alice | F | 13 | 56.5 | 84.0 | 1988-06-12 |
| 2 | Barbara | F | 13 | 65.3 | 98.0 | 1988-12-13 |
| 3 | Carol | F | 14 | 62.8 | 102.5 | 1987-04-17 |
| 4 | Henry | M | 14 | 63.5 | 102.5 | 1987-01-30 |

```
+ Elapsed: 0.00363s, user: 0.001s, sys: 0.002s, mem: 1.58mb
```

Although we used our custom data message handler to demonstrate data transformers, you can pass a dictionary of functions to any of the data message handler classes that are described in this chapter using the transformers parameter on the constructor.

That's all there is to writing your own data message handlers. You just need to create a subclass CASDataMsgHandler and override the __init__ constructor and the getrow method. The constructor creates the list of variable attributes and sets up the data source, and the getrow method returns a specified row of data. Transformers can be defined in the constructor to convert automatically data values to the appropriate form for CAS. With a custom data message handler, you have the capability to load data from any data source into CAS.

## Managing Caslibs

We have used file system path-based caslibs throughout this chapter. These are the most common form of caslib, but there are other types such as HDFS, DNFS, ESP, and Hadoop. Coverage of all of them is beyond the scope of this book, but we cover how to set up and manage a new caslib in this section.

## Creating a Caslib

Suppose that you have a collection of data files in a directory called /research/data/ and you want to create a caslib that enables access to only the files (but not the subdirectories) in that directory. The caslib should be accessible by all sessions and should not be the active caslib.

Consulting the documentation for the addcaslib action, you'll see that we need to use the parameters subdirs, session, and activeonadd. We'll also add a description just to be complete. Here is the code:

```
In [91]: conn.addcaslib(path='/research/data',
    ....:     caslib='research',
    ....:     description='Research Data',
```
