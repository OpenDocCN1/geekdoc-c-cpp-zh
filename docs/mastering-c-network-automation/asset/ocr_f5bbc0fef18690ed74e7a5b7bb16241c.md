```
sudo make install
```

This will download the libtins source code, compile it, and install it on your Linux machine.

# Configure GNS3

Once GNS3 is installed, we need to configure it to support C++. Open GNS3 and go to Edit -> Preferences. Click on the General tab and scroll down to the Command line options section. In the Dynamips path field, type the following:

```
./dynamips -P 5000
```

This command will start the Dynamips emulator on port 5000.

Next, go to the Capture tab and select libpcap as the capture method. In the libpcap path field, type the following:

```
/usr/include
```

This will tell GNS3 where to find the libpcap libraries.

Finally, go to the Capture tab and select the Tins capture method. In the Tins path field, type the following:

```
/usr/local/lib
```

This will tell GNS3 where to find the libtins libraries.

# Create Network Topology

Once GNS3 is configured, we can create a network topology. Click on the New Blank Project button in the toolbar to create a new project. This will open the GNS3 workspace.

To create a network topology, drag and drop network devices from the Devices panel on the left-hand side of the screen. Configure the properties