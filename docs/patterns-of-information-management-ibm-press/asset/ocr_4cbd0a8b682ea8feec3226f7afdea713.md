# Related Patterns

INFORMATION NODE describes the internal mechanisms of an information node. INFORMATION SUPPLY CHAIN covers how information is synchronized between information nodes. The RECOVERY PROVISIONING pattern covers backup/restore and disaster recovery capabilities.

INFORMATION IDENTIFICATION will help with the analysis of the state of the existing information and the design of the new information node. In particular, INFORMATION VALUES PROFILES will understand the state of the information values in an information collection and the SUBJECT AREA DEFINITION can formalize the definition of the affected subject areas. These help identify differences in content and structure between the existing and new information node designs.

INFORMATION NODE UPGRADE covers the migration of information into a new information node.

# Information Node Upgrade

![](bbox=[0.4, 0.43, 0.51, 0.48])

# Context

An organization is upgrading or consolidating one or more information nodes.

# Problem

When an information node is upgraded, how will the new information node reflect the processing that has occurred in the past when the existing information node is decommissioned?

Most information nodes host information collections. When an information node is decommissioned, the information in its local information collections is lost. Does this matter or should the organization do something to preserve the information?

# Example

When MCHS Trading launched its new loyalty card, it needed to migrate all of the existing Stores cardholders to the new loyalty program.

# Forces

+   • Existing dependencies—There may be information processes in other information nodes that are dependent on the existing information node’s information services and the information collections behind them.

+   • Limited capacity to support parallel information nodes—There may be limits on whether the organization can run two parallel environments simultaneously.

+   • New user interfaces and terminology—The new version of the information node will have new capability and some of the existing capability will have changed. This will be reflected in the user interfaces and user messages that are produced.