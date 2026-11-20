# # Set Up Connectivity between Two VPC

Following is a sample demonstration to set up connectivity between two VPCs in Google Cloud:

First, create two VPC networks in separate projects (for demonstration purposes, we'll refer to them as "Project A" and "Project B").

In Project A, create a subnet with IP range 10.1.0.0/16. In Project B, create a subnet with IP range 10.2.0.0/16.

In Project A, go to VPC Network Peering, and click "Create connection".

Fill out the "Create peering connection" form. Under "Name", give a name to the connection (e.g. "Project A to B Peering"). Under "Network", select the VPC network in Project A that you want to connect. Under "Peer network", select "Create new peer" and enter the following information:

+   - Name: Enter a name for the peer network (e.g. "Project B Network").
+   - Remote VPC network: Enter the name or URL of the VPC network in Project B.
+   - IP range: Enter the IP range of the subnet in Project B (i.e. 10.2.0.0/16).
+   - Click "Create".

In Project B, you'll receive a request to accept the VPC network peering connection. Go to VPC Network Peering, and you should see the request. Click "Accept".

Once the connection is established, you can configure routes to enable traffic between the two VPC networks. In Project A, go to "Routes" and create a new route with the following information:

+   - Name: Enter a name for the route (e.g. "Project B Route").
+   - Destination IP range: Enter the IP range of the subnet in Project B (i.e. 10.2.0.0/16).