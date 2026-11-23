
After you have built the application you can test it either by copying it to other computers in your local network and running all instances, or by running multiple instances on one computer. If you choose the latter option you must remember to change the port used for each instance by changing individual config files (copy the contents of the Debug directory on your local computer and edit each config file in turn). The results will be clearer in both ways of testing this application if you also change the username for each instance.

When the peer applications are running, you can use the Refresh button to obtain a list of peers asynchronously. When you have located a peer you can send a default message by clicking the Message button for the peer.

Figure 45-7 shows this application in action with three instances running on one machine. In the figure, one peer has just messaged another and this has resulted in a dialog box.

![](img/70ec1e507fa16a933b9a183760a019c9_1411_0.png)

FIGURE 45-7

Most of the work in this application takes place in the Window_Loaded() event handler for the Window1 window. This method starts by loading configuration information and setting the window title with the username:

```
private void Window_Loaded(object sender, RoutedEventArgs e)
{
    // Get configuration from app.config
    string port = ConfigurationManager.AppSettings["port"];
    string username = ConfigurationManager.AppSettings["username"];
    string machineName = Environment.MachineName;
    string serviceUrl = null;

    // Set window title
    this.Title = string.Format("P2P example - {0}", username);
}
```

Next the peer host address is used along with the configured port to determine the endpoint on which to host the WCF service. The service will use NetTcpBinding, so the URL of the endpoint uses the net.tcp protocol:

```
// Get service url using IPv4 address and port from config file
foreach (IPAddress address in Dns.GetHostAddresses(Dns.GetHostName()))
{
    if (AddressFamily ==
        System.Net.Sockets.AddressFamily.InterNetwork)
    {
        serviceUrl = string.Format("net.tcp://{0}:1/P2PService",
            address, port);
    }
}
break;
}
```

The endpoint URL is validated, and then the WCF service is registered and started:

```
// Check for null address
if (serviceUrl == null)
{
    // Display error and shutdown
    MessageBox.Show(this, "Unable to determine WCF endpoint.",
    "Networking Error", MessageBoxButton.OK, MessageBoxImage.Stop);
    Application.Current.Shutdown();
}

// Register and start WCF service.
wcfService = new P2PService(this, username);
host = new ServiceHost(localService, new Uri(serviceUrl));
MetadataExchangeBehavior mexBehavior = new MetadataExchangeBehavior();
mexBehavior.MetadataExporter.PolicyVersion = PolicyVersion.Policy15;
binding.Security.Mode = SecurityMode.None;
host.AddServiceEndpoint(typeof(IP2PService), binding, serviceUrl);
try
{
    host.Open();
}
catch (AddressAlreadyInUseException)
{
    // Display error and shutdown
    MessageBox.Show(this, "Cannot start listening, port in use.",
    "WCF Error", MessageBoxButton.OK, MessageBoxImage.Stop);
    Application.Current.Shutdown();
}
```

A singleton instance of the service class is used to enable easy communication between the host app and the service (for sending and receiving messages). Also, note that security is disabled in the binding configuration for simplicity.

Next, the System.Net.PeerToPeer namespace classes are used to register a peer name:

```
// Create peer name
peerName = new PeerName("P2P Sample", PeerNameType.Unsecured);

// Prepare peer name registration in link local cloud
peerNameRegistration = new PeerNameRegistration(peerName, int.Parse(port));
peerNameRegistration.Cloud = Cloud.AllLinkLocal;

// Start registration
PeerNameRegistration.Start();
```

When the Refresh button is clicked the refreshButton_Click() event handler uses PeerNameResolver.ResolveAsync() to get peers asynchronously:

```
private void RefreshButton_Click(object sender, RoutedEventArgs e)
{
    // Create resolver and add event handlers
    PeerNameResolver resolver = new PeerNameResolver();
    resolver.ResolveProgressChanged +=
        new EventHandler<PeerNameResolverProgressChangedEventArgs>(
    resolver_ResolveProgressChanged);
    resolver.ResolveCompleted +=
        new EventHandler<PeerNameResolverCompletedEventArgs>(
    resolver_ResolveCompleted);

    // Prepare for new peers
    PeerList.Items.Clear();
    RefreshButton.IsEnabled = false;

    // Resolve unsecured peers asynchronously
    resolver.ResolveAsync(new PeerName("0.P2P Sample"), 1);
}
```

The remainder of the code is responsible for displaying and communicating with peers, and you can explore it at your leisure.

Exposing WCF endpoints through P2P clouds is a great way of locating services within an enterprise, as well as being an excellent way to communicate between peers, as in this example.

## System.Net.PeerToPeer.Collaboration

The classes in the System.Net.PeerToPeer.Collaboration namespace provide a framework you can use to create applications that use the People Near Me service and the P2P collaboration API. As mentioned earlier, at the time of writing this is only possible if you are using Windows Vista or Windows 7.

You can use the classes in this namespace to interact with peers and applications in a number of ways, including

- Signing in and signing out
- Discovering peers
- Managing contacts and detecting peer presence

You can also use the classes in this namespace to invite other users to join an application, and to exchange data between users and applications. However, to do this you need to create your own PNM-capable applications, which is beyond the scope of this chapter.

In the following sections, all the types referred to come from the System.Net.PeerToPeer.Collaboration namespace unless otherwise specified.

## Signing In and Signing Out

One of the most important classes in the System.Net.PeerToPeer.Collaboration namespace is the PeerCollaboration class. This is a static class that exposes numerous static methods that you can use for various purposes, as you will see in this and subsequent sections. You can use two of the methods it exposes, SignIn() and SignOut(), to (unsurprisingly) sign in and sign out of the People Near Me service. Both of these methods take a single parameter of type PeerScope, which can be one of the following values:

- PeerScope.None — If you use this value, SignIn() and SignOut() will have no effect.
- PeerScope.NearMe — This will sign you in to or out of the link local clouds.
- PeerScope.Internet — This will sign you in to or out of the global cloud (which may be necessary to connect to a contact who is not currently on your local subnet).
- PeerScope.All — This will sign you in to or out of all available clouds.

If necessary, calling SignIn() will cause the People Near Me configuration dialog to be displayed.

When a peer is signed in you can use the PeerPresenceInfo.LocalConfigurationInfo property to a value of type PeerPresenceInfo. This enables standard IM functionality, such as setting your status to away. You can set the PeerPresenceInfo.DescriptiveText property to a Unicode string of up to 255 characters, and the PeerPresenceInfo.PresenceStatus property to a value from the PeerPresenceStatus enumeration. The values that you can use for enumeration are as follows.

- PeerPresenceStatus.Away — The peer is away.
- PeerPresenceStatus.BeRightBack — The peer is away, but will be back soon.
- PeerPresenceStatus.Busy — The peer is busy.
- PeerPresenceStatus.Idle — The peer isn't active.
- PeerPresenceStatus.Offline — The peer is offline.
- PeerPresenceStatus.Online — The peer is online and available.
- PeerPresenceStatus.OnThePhone — The peer is busy with a phone call.
- PeerPresenceStatus.OutToLunch — The peer is away, but will be back after lunch.

### Discovering Peers

You can obtain a list of peers near you if you are logged in to the link local cloud. You do this by using the PeerCollaboration.GetPeerNearMe() method. This returns a PeerNearMeCollection object containing PeerNearMe objects.

You can use the Nickname property of PeerNearMe to obtain the name of a peer, IsOnline, to determine whether the peer is online, and (for lower-level operations) the PeerEndPoints property to determine end-points related to the peer. PeerEndPoints is also necessary if you want to find out the online status of a PeerNearMe. You can pass an endpoint to the GetPresenceInfo() method to obtain a PeerPresenceInfo object, as described in the previous section.

### Managing Contacts and Detecting Peer Presence

Contacts are a way in which you can remember peers. You can add a peer discovered through the People Near Me service and from then onward you can connect to them whenever you are both online. You can connect to a contact through link local or global clouds (assuming you have IPv6 connectivity to the Internet).

You can add a contact from a peer that you have discovered by calling the PeerNearMe.AddToContactManager() method. When you call this method you can choose to associate a display name, nickname, and e-mail address with the contact. Typically, though, you will manage contacts by using the ContactManager class.

However you manipulate contacts, you will be dealing with PeerContact objects. PeerContact, like PeerNearMe, inherits from the abstract peer base class. PeerContact has more properties and methods than PeerNearMe. PeerContact includes DisplayName and EmailAddress properties that further describe a PNN peer, for example. Another difference between these two types is that PeerContact has a more explicit relationship with the System.Net.PeerToPeer.PeerName class. You can get a PeerName from a PeerContact through the PeerContact.PeerName property. After you have done this you can proceed to use techniques you looked at earlier to communicate with any endpoints the PeerName exposes.

Information about the local peer is also accessible through the ContactManager class, through the static ContactManager.LocalContact property. This gets you a PeerContact property with details of the local peer.

You can add PeerNearMe objects to the local list of contacts by using either the ContactManager.CreateContact() or CreateContactAsync() method, or PeerName objects by using the GetContact() method. You can remove contacts represented by a PeerNearMe or PeerName object with the DeleteContact() method.

Finally, there are events that you can handle to respond to changes to contacts. For example, you can use the PresenceChanged event to respond to changes of presence for any contacts known by the ContactManager.

### Sample Application

There is a second sample application in the downloadable code for this chapter that illustrates the use of classes in the System.Net.PeerToPeer.Collaboration namespace. This application is similar to the other example, but much simpler. You need two computers that can both sign in to the PNR server to see this application in action, because it enumerates and displays PNN peers from the local subnet.
