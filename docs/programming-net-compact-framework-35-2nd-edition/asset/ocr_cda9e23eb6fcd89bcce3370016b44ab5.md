The properties whose names begin with Pub are used by the scesa20.dll file at the strUrl location to connect to the specified server, find the database, and subscribe to the publication. Because we specified SQL Server Authentication, both at the server and here in our code, we must specify a publisher login and password. That login will be used by scesa20.dll as it subscribes to the publication on the application’s behalf; that is, it will subscribe as “Davolio.” “Davolio,” in turn, will become the user_name value that the publication filter uses. Thus, information about Nancy Davolio’s orders will be synchronized to the device.

# 8.4.3.2 Synchronizing the Data

Once we have subscribed to a publication and once the snapshot agent for that publication has run at least once, we can synchronize with the publication, resulting in the two-way exchange of data between the server and the device.

Listing 8.8 shows the code. It is identical to the subscription code in Listing 8.7 except that the Synchronize method is called instead of the Add-Subscription method.

```
LISTING 8.8: Synchronizing the Device with the Remote Server
private void mitemSynchronize_Click(object sender,
System.EventArgs e)
{
SqlCeReplication replNW = new SqlCeReplication();
try
{
replNW.ExchangeType = ExchangeType.BiDirectional;
replNW.InternetUrl = strURL;
replNW.InternetLogin = "";
replNW.InternetPassword = "";
replNW.Publisher = "SNOWDEN";
replNW.PublisherDatabase = "Northwind";
replNW.Publisher = "EmployeeOrderInfo";
replNW.PublisherSecurityMode =
SecurityType.DBAuthentication;
replNW.PublisherLogin = "Davolio";
replNW.PublisherPassword = "Nancy";
replNW.Subscriber = "YaoDurant";
replNW.SubscriberConnectionString = strConnLocal;
replNW.Synchronize();
}
catch( SqlCeException exSQL )
{
```