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