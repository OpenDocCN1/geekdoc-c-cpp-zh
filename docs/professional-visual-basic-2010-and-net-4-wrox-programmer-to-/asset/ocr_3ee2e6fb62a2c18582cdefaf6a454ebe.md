Once you have signed and built the assembly, the next steps are to create a key in the database based on the signature of the assembly and create a user who will be associated with the key. This is done using a T-SQL query. Run the following query in SQL Management Studio (update the path to the DLL as appropriate for your machine):

```
USE master
GO
CREATE ASYMMETRIC KEY FooStoreKey
FROM EXECUTABLE FILE = 'C:\\FooStore.dll'
GO
CREATE LOGIN FooUser
FROM ASYMMETRIC KEY FooStoreKey
GO
GRANT EXTERNAL ACCESS ASSEMBLY TO FooUser
GO
```

Creating a new asymmetric key must be done from the master database. The DLL listed in the FROM EXECUTABLE FILE clause should be the DLL you have just created in Visual Basic; adjust the path in the SQL statement to match the location of your DLL. Once the key is created, you can create a new login based on this key and provide that user with external access. You should also add that login to the database and give it permission to access the desired objects.

Now that the assembly is capable of accessing external sites, we are ready to begin coding the function that will convert the addresses to latitude and longitude (that is, geocode the address). Several companies sell databases or services that provide this capability. However, Yahoo has a free Web service that will geocode addresses. It can be called up to 5,000 times a day, more than enough for this sample (but probably not enough for a real sale).

The Geocode service is accessed by sending a GET request to http://api.local.yahoo.com/MapService/V1/geocode with the parameters provided in Table 12-6.

# TABLE 12-6: Parameters for Accessing the Geocode Service

| PARAMETER | DESCRIPTION |
|---|---|
| appid | (Required) The unique string used to identify each application using the service. Note that this parameter name is case-sensitive. For testing purposes, you can use YahooDemo (used by the Yahoo samples themselves). However, your own applications should have unique application IDs. You can register them at http://api.search.yahoo.com/webservices/register_application. |
| street | (Optional) The street address you are searching for. This should be URL-encoded. That is, spaces should be replaced with + characters, and high ASCII or characters such as <, >, ., etc., should be replaced with their equivalent using %## notation. |
| city | (Optional) The city for the location you are searching for. This should be URL-encoded, although this is really only necessary if the city name contains spaces or high ASCII characters. |
| state | (Optional) The U.S. state (if applicable) you are searching for. Either the two-letter abbreviation or full name (URL-encoded) will work. |
| zip | (Optional) The U.S. zip code (if applicable) you are searching for. This can be in either 5-digit or 5+4-digit format. |
| location | (Optional) A free-form field of address information containing the URL-encoded and comma-delimited request. This provides an easier method for querying, rather than setting, the individual values listed above. For example: location=1600+Pennsylvania+Avenue,NW,+Washington,+DC |