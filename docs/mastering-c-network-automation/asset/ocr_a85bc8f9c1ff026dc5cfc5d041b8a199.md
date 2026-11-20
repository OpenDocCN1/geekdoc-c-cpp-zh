+   - Monitoring: Azure Load Balancer integrates with Azure Monitor to provide metrics and logs for monitoring the load balancer and its backend pool instances.
+   - Traffic distribution: You can control how the Azure Load Balancer distributes traffic to the backend pool instances by configuring load balancing algorithms and session persistence.
+   - SSL offloading: Azure Load Balancer supports SSL offloading, which enables the load balancer to terminate SSL/TLS connections and forward decrypted traffic to the backend pool instances.
+   - Availability zones: Azure Load Balancer supports deployment in availability zones, which provides additional fault tolerance and high availability.

# Create Load Balancers using Azure Portal

Following is an example of how to create an Azure Load Balancer using the Azure portal:

+   - Go to the Azure portal and select "Create a resource".
+   - Search for "Load Balancer" and select "Load Balancer".
+   - Select the subscription, resource group, and name for the load balancer.
+   - Select the type of load balancer - Standard or Basic.
+   - Configure the frontend IP address and port.
+   - Configure the backend pool and health probe.
+   - Configure the load balancing rule.
+   - Review and create the load balancer.

Once the load balancer is created, you can manage it from the Azure portal or using the Azure CLI or PowerShell.