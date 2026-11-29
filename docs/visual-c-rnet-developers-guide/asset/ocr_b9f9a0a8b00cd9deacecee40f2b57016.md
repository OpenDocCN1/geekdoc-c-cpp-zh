```
" ;Jet OLEDB:Create System Database=False;Jet OLEDB:Encrypt Data base=False;Jet OLEDB:Don't Copy Locale on Compact=False;Jet OLEDB:Com pact Without Replica Repair=False;Jet OLEDB:SFP=False"
```

Normally, you'll place this entire connection string on one line in the source code. You'll need to modify the Source portion of the string to match your system setup. In addition, the string doesn't have to be this long. The example shows the vast majority of the settings for a Access database connection. Visual C++ will work just fine with a short string—you just won't have as much control over the connection.

# Configuring the Data Selection Command

The oleDbSelectCommand1 command requires two parameters as input. First, you need to tell the command which connection to use with the Connection property. The example uses a value of FoodConnection because that's the connection in this case. Next, you need to provide a command for selecting data from the database. Here's the command string used in this case (it would normally appear on a single line in the source code):

```
"SELECT Food_ID, Name, Price, Purchase, Quantity, Storage_Life FROM Food Orders ORDER BY Food_ID, Purchase DESC";
```

As you can see, this simple SQL statement tells which fields to select from the FoodOrders view and then tells how to order it. The DESC keyword tells Access to order the Purchase field in descending order.

# Filling the Dataset with Data

The configuration process is for naught without a single command to activate the various objects. You must provide this line of code after the data connection is completed or the data grid will remain blank:

```
FoodAdapter->Fill(FoodDataSet);
```

All that this command does is tell the data adapter to fill the dataset with data. Without the command, the application will create a connection to the database, but will never place anything in the dataset. Because the data grid relies on the dataset for information, the data grid will assume there's no data to display.

> Note
> You must perform all the database object configuration and fill the dataset before you begin creating the data grid. The data grid code that appears in Listing 9-1 depends on a fully functional database connection and a full dataset. In many cases, you'll obtain odd results if you create the data grid first, then attempt to create the database connection. In a few cases, the application will simply report the dataset is Null and refuse the run.

# Providing Record Movement Event Handlers

The user is going to want to move from record to record without manually clicking the cell each time. In addition, you might need some method to move from record to record when adding automation to the application. Developers normally provide two or three methods of record pointer movement, all of which use the same code: toolbar button, menu command, and keyboard shortcut. Listing 9-6 shows the record movement code we'll use for this example.