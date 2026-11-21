# Four modes for storing session state data

| Mode | Description |
|---|---|
| In-process | Stores the data in IIS server memory in the same process as the application. This is the default, but it's only suitable when a single server is used for the application. |
| State Server | Stores the data in server memory under the control of the ASP.NET state service. This service can be accessed by other IIS servers, so it can be used when an application is hosted on a web farm. |
| SQL Server | Stores the data in a SQL Server database. This mode is used for applications that require more than one IIS server. This mode is slower than In-process mode and State Server mode, but it's the most reliable. |
| Custom | Lets you write your own session state store provider class for session state data. |

# Two options for tracking session IDs

| Option | Description |
|---|---|
| Cookie-based | Uses cookies. |
| Cookieless | The session ID is encoded as part of the URL. |

# Attributes of the session state element in the Web.config file

| Attribute | Values |
|---|---|
| Mode | Off, InProc (the default), StateServer, SQLServer, or Custom. |
| Cookieless | UseCookies (the default). AutoDetect uses cookies if they're supported and a query string if they're not. UseUri uses a query string. |
| Timeout | The minutes that a session should be maintained without any user activity. The default is 20. |
| StateConnectionString | The server name or IP address and port number (always 42424) of the server that runs the ASP.NET state service. |
| SqlConnectionString | A connection string for the instance of SQL Server that contains the database that's used to store the session state data. |
| AllowCustomSqlDatabase | A Boolean value that determines if the SqlConnectionString can specify the name of the database used to store state information. |

# A sessionState element in the Web.config file that uses in-process mode

```
<system.web>
<sessionState mode="InProc" cookieless="AutoDetect" timeout="30" />
</system.web>
```

# Description

+   * The programming requirements for all four session state modes are the same, but the State Server and SQL Server modes require objects in session state to be serializable. To make an item serializable, add a Serializable attribute to its class declaration.