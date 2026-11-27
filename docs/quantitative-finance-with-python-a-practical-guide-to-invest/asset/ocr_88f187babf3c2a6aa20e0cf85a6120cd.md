databases, and the pyodbc module in Python can be used to make this type of connection seamlessly. The following code snippet can be used to connect to a SQL Server database using an ODBC connection:

```
import pyodbc
import pandas as pd
connection_string = 'Driver={SQL Server};Server={server_name};
Database={db_name};UID={user_id};PWD={password};'
db = pyodbc.connect(connection_string)
qry = 'select * from table'
df = pd.read_sql_query(qry, db)
```

In this coding example we import the pyodbc module and use its connect function to create a database connection object. To call the connect function we need to pass certain information related to the database that we are connecting to, such as the database and server name, and login credentials. Next, we rely on the built-in pandas function read_sql_query to execute a SQL query created via a string, using that connection object. Also notice that the read_sql_query function within the pyodbc module returns a pandas data frame. This means that the results retrieved from a database will be easy to transform, merge or aggregate with other data sources. While connecting to a database is important, it is clearly only useful if we know how to build the underlying queries themselves, which we provide an introduction to in the text's supplementary materials.

# 6.3 COMMON FINANCIAL DATASETS

In finance we encounter many different types of datasets that we are trying to model. Perhaps most commonly, we find ourselves working with price history for a particular asset, such as a stock, commodity or currency. This will be true in many applications, such as risk management, where we are looking to model the expected risk in each particular asset. It will also be true in many other buy-side applications, such as building forecasting models in order to try to predict movements of the underlying asset. Other times, we may need to work with options data, in which case we will need to be able to assemble and make sense of option prices from different strikes and expiries. When doing this, we need to ensure that they are consistent and arbitrage free, prior to analyzing them. This will be true in options trading applications, and also in applications that require pricing exotic options. In other cases, we may need to work with fundamental or economic data. For example, we might hypothesize that some balance sheet or fundamental corporate data has predictive ability for future stock returns. Lastly, in the world of fixed income, and in particular mortgage backed securities, we may need to work with extremely large datasets that contain loan level information for all underlying borrowers. In this case we might be interested in various information that helps us understand the underlying customer's financial health, such as credit score, debt balances, etc. This will naturally be a big data problem as these types of securities often have very large universes of loans that underlie them. In the following sections, we comment on the structure of different financial datasets that