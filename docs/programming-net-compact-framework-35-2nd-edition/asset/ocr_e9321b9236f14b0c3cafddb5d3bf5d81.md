```
HandleSQLException(exSQL);
}
finally
{
replNW.Dispose();
}
}
```

Synchronization brings new data and schemas, if necessary, to the device and closes the connection to the server. Because we have not previously synchronized, there is no data already on our device that came from the remote server and therefore no data that will be returned to the server during this synchronization.

Our sample application has methods that select all rows from mysObjects and mysConstraints and display the results in the DataGrid controls. Figures 8.13 and 8.14 show the information presented by these routines, respectively. We can see that both tables and constraints have been propagated from the server to the device.

# 8.4.3.3 Modifying the Data at the Device

Once the data is on our device, we can add, update, and delete as covered in Chapter 6 and in accordance with the restrictions described in Table 8.3 earlier in this chapter. Listing 8.9 shows a simple example.

![](bbox=[0.31, 0.58, 0.64, 0.86])

FIGURE 8.13: Objects after Synchronization