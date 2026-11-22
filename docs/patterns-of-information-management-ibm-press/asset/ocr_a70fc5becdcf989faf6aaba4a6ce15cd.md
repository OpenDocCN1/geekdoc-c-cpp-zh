+   • Dispersed information is inconsistent—Combining information from disparate information collections takes care to ensure proper correlation is made as the information is brought together. The effort required to do this may be too much to do on demand—particularly when it requires human judgment to handle the edge cases.

# Solution

Partition the request into calls to other information services that between them have access to the requested information—then combine and return the results.

The triggered information service calls an INFORMATION SERVICE TRIGGER to start or invoke an INFORMATION PROCESS. This information process is responsible for calling the multiple information services and combining the results. See Figure 5.10.

![](bbox=[0.235, 0.375, 0.745, 0.735])

# Consequences

# Benefits:

+   • The triggered information service can be used to correlate information from multiple sources together. It can also initiate work in another information node.