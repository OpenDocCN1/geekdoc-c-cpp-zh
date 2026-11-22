+   • Populating and maintaining information collections stored in a data warehouse, data mart, or Master Data Management hub
+   • Transforming and delivering messages from incoming information nodes to operational applications

# Related Patterns

The INFORMATION LOCATION and SUBJECT AREA DEFINITION patterns can provide information on new metadata to incorporate into the data lineage views. The INFORMATION VALUES PROFILE, SEMANTIC TAGGING, and SEMANTIC MAPPING patterns can supplement the data lineage.

# Summary of Information Identification

The information identification patterns describe the types of documentation that is useful to record your organization’s information architecture. Next is the information provisioning patterns that describe how information is supplied to information processes.

# Information Provisioning Patterns

Consider an information process running in an information node. How is information supplied to this process? That is the question that the information provisioning patterns seek to answer.

The most appropriate approach to information provisioning is dependent on a number of factors:

+   • What is the best source, or sources, of information?
+   • Where is this source located? Can the information be used directly in its current location or does it need to be moved or copied?
+   • How many other information processes need the same information and where are these information processes located?
+   • How much information is required? How large is the collection of information that is to be provisioned? Any copies will take up storage and there will need to be an initial load of the new collection to set it up. If we create a new copy, how long will it be needed for the initial load?
+   • How frequently does this information change? Any modifications to the original collection(s) may have to be sent to any copies. How much information will be flowing on an ongoing basis?
+   • What are the regulations and company policies that affect this information? For example, are there privacy, security, and other legal constraints affecting the distribution of this information?