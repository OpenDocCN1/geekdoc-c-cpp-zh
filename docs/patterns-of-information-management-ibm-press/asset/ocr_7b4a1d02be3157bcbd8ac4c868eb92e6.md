# Consequences

# Benefits:

+   • The destination information collection in the information supply chain will contain corrected data content.

# Liabilities:

+   • If the volume of incorrect data is too high, particularly where manual review is required, data correction can be very costly.

+   • If there are many different information flows within the information supply chain, data correction may be applied from differing “authoritative” sources, resulting in further data quality issues across the information supply chain.

# Example Resolved

In the case of MCHS Trading’s incorrect address data from the Stores Account information node, the addresses are first validated using the CHECK DATA pattern:

+   • Identify the rule that the address data violated.

+   • Where the City, State, and Postal Code were not valid combinations, apply the ENRICH DATA pattern to provide the correct data and update the record. Recycle the record into the information supply chain.

+   • Where the City, State, and Postal Code were not valid combinations and could not be resolved through data enrichment or the address information cannot be resolved, manually review the data. Send a report or request to the Stores system to contact the customer and update the address.

+   • Once a record has been automatically resolved or manually reviewed, remove the record from the STAGING AREA.

# Known Uses

Information should be corrected as soon as it is found to be invalid because it may cause confusion and mislead decision makers if it remains in its current state. Applications may incorporate steps to correct data. Data stewardship functions, particularly within Master Data Management, may include data correction. Web services and business processes may include steps to address and correct information.

# Related Patterns

The INFORMATION QUALITY REMEDIATION PROCESS pattern coordinates information values correction where human intervention is required. The CHECK DATA pattern can be used to reassess the data after corrections are applied. CORRECT DATA occurs as a step in an INFORMATION PROCESS.