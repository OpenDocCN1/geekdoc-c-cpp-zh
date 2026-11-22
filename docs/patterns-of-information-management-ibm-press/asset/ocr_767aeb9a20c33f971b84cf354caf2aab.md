# Cache Provisioning

![](bbox=[0.355, 0.115, 0.475, 0.175])

# Context

How is information supplied to an information process?

# Problem

A critical information collection may occasionally be offline or not able to provide information fast enough for the consuming information processes.

How does a consuming information process continue to operate?

# Example

MCHS Trading's E-Shop application is responsible for capturing customer orders through the Internet. The E-Shop is expected to be available twenty-four hours per day, seven days a week (24/7) for customers to place their orders, but the applications handling the customer and product details required for the orders are offline at scheduled intervals to address daily processing requirements.

# Forces

+   - Information collections are not always available—The information collections from which the information is obtained are not accessible.
+   - Information values change over time—Any copies of information need to be kept synchronized with the master usage information collection.

# Solution

Keep a relevant subset of information for the consuming information processes in memory and refresh it as appropriate.

The area where the information is held in memory is called a cache. There are two approaches for provisioning the cache:

+   1. An additional information provisioning process pre-populates the cache with all of the information from the information collection and copies the latest values from the critical information collection into the cache as they become available. The consuming information processes access the cache whenever they wants some information.
+   2. The consuming information process calls an information service. The information service checks to see if the requested information is in the cache. If it is (and has not been in the cache too long and become stale), this value is used; otherwise, the requested values are retrieved from the information collection. They are then placed in the cache and returned to the requester.