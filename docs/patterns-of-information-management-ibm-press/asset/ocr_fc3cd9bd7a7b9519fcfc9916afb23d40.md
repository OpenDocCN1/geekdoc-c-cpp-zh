# Table 4.15 Collection-Level Provisioning Patterns Summary

| Icon | Pattern Name | Problem | Solution |
| :--- | :--- | :--- | :--- |
| [Icon] | SNAPSHOT PROVISIONING | A team needs its own copy of some information for analyzing or for experimenting with. | Schedule an information flow from each of the source information collections to transfer the information to an information collection that will contain the snapshot of information. |
| [Icon] | MIRRORING PROVISIONING | When a new information process is introduced, or updated, the reference information it requires is not always available at a suitable class of service. | Create new information collections for the information process and regularly provision them from other sources of information. |
| [Icon] | PEER PROVISIONING | An organization needs to keep the information in multiple master information collections synchronized. | Each time an information entry in any of the information collections changes, the updated information values are sent to the other collections. |
| [Icon] | EVENT-BASED PROVISIONING | An information process needs to keep track of when particular events occur, either locally or in other parts of the organization. | Collect together the events into a well-known information collection that the information process can access. |
| [Icon] | RECOVERY PROVISIONING | The infrastructure supporting an information collection may fail. How do we restore the information to the information supply chain? | Maintain an ongoing backup copy that is physically separate and secure. Ensure there is an alternative infrastructure to host the restored collection. |

# Snapshot Provisioning

![](bbox=[0.38, 0.72, 0.51, 0.77])

# Context

How is information supplied to an information process?

# Problem

A team needs its own copy of some information for analyzing or for experimenting with.

Often, this is for a specific project where the team wants to make experimental changes to aspects of the information to understand the effects. By using a copy, the team can perform the experiments without disrupting the existing business.