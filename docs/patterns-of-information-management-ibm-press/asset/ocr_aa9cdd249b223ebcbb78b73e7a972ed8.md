7. Information provisioning processes can be started in the information broker by invoking TRIGGERING INFORMATION SERVICES.

# Consequences

# Benefits:

+   • The information broker makes it easy to update the provisioning information processes that support the movement of information along the information supply chain.

# Liabilities:

+   • This is another server to manage and ensure it is available.

# Example Resolved

The information processes that move the product details are part of a PARTITIONED DISTRIBUTION information flow. They are hosted together in an information broker. This solution is also using a STAGING AREA to hold the intermediate results and LOOK-UP TABLE NODE for translating code values from the source code values to the destination code values. This is illustrated in Figure 5.46.

![](bbox=[0.051, 0.505, 0.852, 0.805])

**Figure 5.46** Distribution of information through an information broker.

The numbers on the diagram in Figure 5.46 refer to these notes:

+   1. The first information process receives details of a product in an INFORMATION PAYLOAD. It is responsible for deciding which of the downstream information nodes needs to receive details about a particular product.