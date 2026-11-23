```
"DELETE Categories WHERE CategoryID = 3";
cmdndLocal.ExecuteNonQuery();

cmdndLocal.CommandText =
   " INSERT Categories ( CategoryName ) " +
   " VALUES ( 'new Category I' ) ";
cmdndLocal.ExecuteNonQuery();
}
catch ( SqlCeException exSQL )
{
   HandleSQlException(exSQL);
}
finally
{
   cmdndLocal.Dispose();
   connLocal.Close();
}
}
```

Figure 8.6 shows the Categories data after modification. The row for CategoryID = 3 has been deleted, the row for CategoryID = 2 has been modified, and a new row with CategoryID = 10 has been added.

The inserted and modified rows are marked in the s_operation column; the deleted row is represented in the MySysRDA_Tombstone table.

![](bbox=[0.34, 0.54, 0.65, 0.82])

Figure 8.6: The Categories Table after Updates