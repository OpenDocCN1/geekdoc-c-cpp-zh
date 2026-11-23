```
NetworkInfo.State state = mobileNetwork.getState();
NetworkInfo.DetailedState detailedState = mobileNetwork.getDetailedState();
```

# Finding and Configuring Network Preferences and Controlling Hardware Radios

The Connectivity Manager can also be used to control network hardware and configure failover preferences.

Android will attempt to connect to the preferred network whenever an authorized application requests an Internet connection. You can find the current, and set the preferred, network using the getNetworkPreference and setNetworkPreference methods, respectively, as shown in the following code snippet:

```
int networkPreference = connectivity.getNetworkPreference();
connectivity.setNetworkPreference(NetworkPreference.PREFER_WIFI);
```

If the preferred connection is unavailable, or connectivity on this network is lost, Android will automatically attempt to connect to the secondary network.

You can control the availability of the network types using the setRadio method. This method lets you set the state of the radio associated with a particular network (Wi-Fi, mobile, etc.). For example, in the following code snippet the Wi-Fi radio is turned off and the mobile radio is turned on:

```
connectivity.setRadio(NetworkType.WIFI, false);
connectivity.setRadio(NetworkType.MOBILE, true);
```

# Monitoring Network Connectivity

One of the most useful functions of the Connectivity Manager is to notify applications of changes in network connectivity.

To monitor network connectivity create your own Broadcast Receiver implementation that listens for ConnectivityManager.CONNECTIVITY_ACTION broadcast Intents. Such Intents include several extras that provide additional details on the change to the connectivity state. You can access each extra using one of the static constants available from the ConnectivityManager class:

+   EXTRA_IS_FAILOVER A Boolean that returns true if the current connection is the result of a failover from a preferred network.

+   EXTRA_NO_CONNECTIVITY A Boolean that returns true if the device is not connected to any network.

+   EXTRA_REASON If the associated broadcast represents a connection failure, this string value includes a description of why the connection attempt failed.

+   EXTRA_NETWORK_INFO Returns a NetworkInfo object containing more fine-grained details about the network associated with the current connectivity event.

+   EXTRA_OTHER_NETWORK_INFO After a network disconnection this value will return a NetworkInfo object populated with the details for the possible failover network connection.

+   EXTRA_EXTRA_INFO Contains additional network-specific extra connection details.