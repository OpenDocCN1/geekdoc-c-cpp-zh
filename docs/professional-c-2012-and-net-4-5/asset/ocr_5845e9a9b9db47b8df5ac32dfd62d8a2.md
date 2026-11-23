PeerNameRecordCollection parameter you can use to obtain a complete list of the peer name records that were found.

The following code shows an implementation of event handlers for these events:

```
private pnrs_ResolveProgressChanged(object sender,
    ResolveProgressChangedEventArgs e)
{
    // Use e.ProgressPercentage (inherited from base event args)
    // Process PeerNameRecord from e.PeerNameRecord
}

private pnrs_ResolveCompleted(object sender,
    ResolveCompletedEventArgs e)
{
    // Test for e.IsCancelled and e.Error (inherited from base event args)
    // Process PeerNameRecordCollection from e.PeerNameRecordCollection
}
```

After you have one or more PeerNameRecord objects you can proceed to process them. This PeerNameRecord class exposes Comment and Data properties to examine the comment and data set in the peer name registration (if any), a PeerName property to get the PeerName object for the peer name record, and, most important, an EndPointCollection property. As with PeerNameRegistration, this property is a System.Net.IPEndPointCollection collection of System.Net.IPEndPoint objects. You can use these objects to connect to endpoints exposed by the peer in any way you want.

# Code Access Security in System.Net.PeerToPeer

The System.Net.PeerToPeer namespace also includes the following two classes that you can use with Code Access Security (CAS). See Chapter 22, “Security,” for more details.

+   PnrpPermission, which inherits from CodeAccessPermission

+   PnrpPermissionAttribute, which inherits from CodeAccessSecurityAttribute

You can use these classes to provide permissions functionality for PNRP access in the usual CAS way.

# Sample Application

The downloadable code for this chapter includes a sample P2P application (P2PSample) that uses the concepts and namespace introduced in this section. It is a WPF application that uses a WCF service for a peer endpoint.

The application is configured with an application configuration file, in which you can specify the name of the peer and a port to listen on as follows (code file App.config):

```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
<appSettings>
<add key="username" value="Christian" />
<add key="port" value="8731" />
</appSettings>
</configuration>
```

After you build the application, you can test it either by copying it to other computers in your local network and running all instances, or by running multiple instances on one computer. If you choose the latter option, you must remember to change the port used for each instance by changing individual config files. (Copy the contents of the Debug directory on your local computer and edit each config file in turn.) The results are clearer in both ways to test this application if you also change the username for each instance.