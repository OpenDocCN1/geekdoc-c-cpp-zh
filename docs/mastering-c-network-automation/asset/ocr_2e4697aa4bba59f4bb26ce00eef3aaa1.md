# Create Subnets

In Google Cloud, you can create subnets in two modes: automate and custom. The automate mode automatically assigns IP addresses to VM instances, while the custom mode allows you to manually configure the IP addresses.

# Subnets in Automate Mode

To create subnets in automate mode, follow these steps:

+   - Go to the VPC network section of the Google Cloud Console.
+   - Click on the VPC network where you want to create the subnet.
+   - Click on the "Create subnet" button.
+   - In the "Subnet creation mode" section, select "Automatically allocate IP ranges".
+   - Enter a name for the subnet.
+   - Select the region where you want the subnet to be located.
+   - Enter the IP address range for the subnet in CIDR notation.
+   - Select the "Private Google access" checkbox if you want to enable private access to Google APIs and services from this subnet.
+   - Click on the "Create" button to create the subnet.

# Subnets in Custom Mode

To create subnets in custom mode, follow these steps:

+   - Go to the VPC network section of the Google Cloud Console.
+   - Click on the VPC network where you want to create the subnet.
+   - Click on the "Create subnet" button.
+   - In the "Subnet creation mode" section, select "Custom mode".
+   - Enter a name for the subnet.
+   - Select the region where you want the subnet to be located.
+   - Enter the IP address range for the subnet in CIDR notation.
+   - Click on the "Add subnet" button to add the subnet.
+   - Repeat steps 5-8 to add additional subnets if necessary.
+   - Click on the "Create" button to create the subnets.