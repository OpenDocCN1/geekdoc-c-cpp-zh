```
# Load the data into the database
In [61]: cur.executemany('''INSERT INTO iris
(sepal_length,
    ...:
    ...:
    ...:
    ...:
    ...:
    ...:     sepal_width,
    ...:     petal_length,
    ...:     petal_width,
    ...:     species)
    ...: VALUES (?, ?, ?, ?, ?);''',
rows)
Out[61]: <sqlite3.Cursor at 0x7fbf3eedd810>
```

```
In [62]: sqlc.commit()

# Verify that the data looks correct
In [63]: cur.execute('SELECT * from iris')
Out[63]: <sqlite3.Cursor at 0x7fbf3b9afb90>
```

```
In [64]: cur.fetchmany(5)
Out[64]:
[(5.1, 3.5, 1.4, 0.2, 'setosa'),
 (4.9, 3.0, 1.4, 0.2, 'setosa'),
 (4.7, 3.2, 1.3, 0.2, 'setosa'),
 (4.6, 3.1, 1.5, 0.2, 'setosa'),
 (5.0, 3.6, 1.4, 0.2, 'setosa')]
```

Now that we have a database with a table in it, we can connect to the table using the SQLite data message handler and load the iris table into CAS. To do this, we need to create an SQLAlchemy engine. Then, we pass that engine and the name of the table to SQLiteTable.

```
# Create the SQLAlchemy database engine
In [65]: eng =
    dmh.SQLTable.create_engine('sqlite:///iris.db')

# Create the data message handler
In [66]: sqldmh = dmh.SQLTable('iris', eng)

# Load the database table into CAS
In [67]: out = conn.addtable(table='iris_sql',
    caslib='casuser',
    *sqldmh.args.addtable)
```