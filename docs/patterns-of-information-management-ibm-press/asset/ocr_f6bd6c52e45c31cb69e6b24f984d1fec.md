+   * New information structures and relationships—The new version of the information node will probably have new implementations of the information collections that have the information formatted differently from the existing information collections. These new collections may have different relationships or dependencies across information elements.

+   * Private information collections—Information processes may have many of the integrity rules and interpretation logic for their information collections hard-coded in their logic so it is difficult for new information processes to interpret the contents of the information collections through its information services.

+   * Legal or other obligations—Obligations to maintain information for a specified period of time may require that the information collection from the old information node be saved and available in a specific state.

+   * Obsolete information—If an information node is no longer used for everyday business, its content becomes out of date or stale.

# Solution

Migrate, refresh, and reconnect the information from the existing information node to the new one.

To prepare the new version for operation, extract a copy of the information from the existing information node, reengineer it to the requirements of the new information node, and store it in the upgraded information node. Repeat the process with any changes made to the information in the existing information node until the new information node starts processing work.

If the new information node is to be run in parallel with the old information node, both should be set up to process the same work and the information in their information collections should remain logically consistent. Checks should be made to ensure it is the case.

When it is time for the old information node to discontinue operation, the provisioning of downstream information supply chains will be swapped over to the upgraded information node.

Note: If the existing information node has failed and there are no plans to put it into production, use RECOVERY PROVISIONING to load the latest information it processed and transfer it to the new information node.

# Consequences

# Benefits:

+   * Migrating information from an obsolete information node to one that will be actively involved in the organization’s operations enables the complete shutdown and decommissioning of the obsolete information node. Using this approach enables the new information node to be prepared in advance of the shutdown of the old information node so the cutover time is as short as possible.