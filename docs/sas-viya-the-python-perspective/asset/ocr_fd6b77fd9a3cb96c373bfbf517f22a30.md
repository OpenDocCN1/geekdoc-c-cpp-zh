```
28     0           0     0
29    20 DATETIME   0     0
30    10           0     0
31   251           0     0
32    12           0     0
33   101           0     0
34    12           0     0

[35 rows x 8 columns]

+ Elapsed: 0.00075s, user: 0.001s, mem: 0.166mb
```

You can see that unlike HTML, the datetime column was automatically detected and put into the correct column type. Again, you can pass any of the Pandas read_excel arguments to the Excel data message handler to modify the behavior of the parsing.

If you already have a Pandas DataFrame or you just want to use the Pandas file reader functions directly, you can advance to the PandasDataFrame data message handler.

# The PandasDataFrame Data Message Handler

Most of the data message handlers that are supplied by SWAT are subclasses of the PandasDataFrame data message handler class. This data message handler class handles all of the work in computing the CAS data types, constructing data buffers, and passing them to the server. The subclasses merely have to parse data into a Pandas DataFrame and then pass it to the PandasDataFrame class to handle the transfer of data to the server. Rather than using one of the convenience classes, let's just use the PandasDataFrame class directly.

Just so that you can see what is going on behind the scenes in the Excel data message handler, let's repeat the example from the previous section but parse the Excel file on our own and then pass the result to PandasDataFrame. This exercise provides insight into writing your own data message handlers.

In the following example, we first parse the Excel file into a DataFrame, then we load it into CAS.

```
# Import Pandas
In [50]: import pandas as pd
```