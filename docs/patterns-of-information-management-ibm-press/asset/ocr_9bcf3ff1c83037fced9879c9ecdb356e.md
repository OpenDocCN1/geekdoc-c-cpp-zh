Information reengineering occurs as a step in an INFORMATION PROCESS. This step may be implemented in the information process that needs to consume the information, in an information process implementing an INFORMATION FLOW, or in an information process that is part of a TRIGGERING INFORMATION SERVICE.

# Specialist Information Reengineering Steps

The remaining information reengineering step patterns describe specific types of reengineering. These patterns are summarized in Table 8.2.

| Icon | Pattern Name | Problem | Solution |
| :--- | :--- | :--- | :--- |
| [Icon] | RESTRUCTURE DATA | An information process is not able to consume information that is structured differently from the intended information collection. | Use a mapping between the current structure and the intended structure to transform the information. |
| [Icon] | STANDARDIZE DATA | An information process is not able to consume some information because the values are not correctly stored in the information structure. | Analyze and categorize the values in the information. Move them to the correct slots in the information structure. |
| [Icon] | ENRICH DATA | An information process is not able to consume some information because the values are incomplete. | Use either an authoritative source or an algorithm to add the missing information. |
| [Icon] | CLASSIFY DATA | Information values need to be grouped according to a business rule, analytics model, or decision model. | Step through the information values running the business rule, analytics model, or decision model against each group as appropriate. Record the classification based on the business rule. |
| [Icon] | CHECK DATA | An information node must not store incorrect information. | Review the information values and flag those that are incorrect for remediation. |
| [Icon] | CORRECT DATA | Information values are incorrect. | Use either an authoritative source or an algorithm to correct the information. This may require human intervention. |