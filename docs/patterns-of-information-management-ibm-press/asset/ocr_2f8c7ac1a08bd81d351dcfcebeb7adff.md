![](bbox=[0.05, 0.1, 0.75, 0.41])

Figure 6.6 Partitioned Routing solution.

# Consequences

# Benefits:

+   * Complexity is reduced in the source and destination information nodes.
+   * Information flows can be standardized and reused in multiple conditions.
+   * Variability in access to information nodes can be accommodated.
+   * Processing time for all information may be reduced.
+   * Only information requiring additional processing needs to be partitioned reducing the volume of information through that information node.

# Liabilities:

+   * Information flows can increase latency between information nodes, particularly if some information must wait for the processing of partitioned information to complete.
+   * Information flows may require additional storage capacity for new staging nodes.
+   * Rules for partitioning must be maintained and may not readily respond to changing business conditions.

# Example Resolved

MCHS Trading introduces a partitioned routing through a new information node to handle the additional processing needed for name and address information on E-Shop orders. This includes specialized INFORMATION REENGINEERING steps to STANDARDIZE DATA. ENRICH