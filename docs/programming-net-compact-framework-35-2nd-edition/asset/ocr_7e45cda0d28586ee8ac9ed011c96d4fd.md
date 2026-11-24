```
SqlCommand cmdDB = new SqlCommand(strSQL, connDB);
SqlCeDataReader drdrDB;

// Open the connection.
connDB.Open();

// Submit the SQL statement and receive
// the SqlCeReader for the one-row
// results set.
drdrDB = cmdDB.ExecuteReader();

// Read the first (only) row.
// Display it. Close the reader.
if ( drdrDB.Read() )
{
    LoadControlsFromRow(drdrDB);
}
drdrDB.Close();

// Close the connection.
connDB.Close();
}
```

![](bbox=[0.33, 0.47, 0.66, 0.75])

Figure 6.13: The Output from a join Using
the Alternative LoadOneProduct Method

We mentioned earlier that the DataReader object returned from the ExecuteReader method is not yet positioned to the first row. But it is already open, and it is your responsibility to close it. Unlike the desktop DataReader objects, which live in the multiuser environment, the SqlCeDataReader object was written for the mobile-device world. This means you can have