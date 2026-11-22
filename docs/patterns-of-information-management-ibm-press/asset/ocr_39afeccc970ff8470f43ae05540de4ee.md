+   2. An INFORMATION ASSET HUB to host the information registry. This has one or more information collections to host the information coming from the source information nodes.

+   3. An INFORMATION MATCHING PROCESS to combine the values from related information entries that originate from the different source information collections.

+   4. INFORMATION SERVICES enable information processes to request the results of the information matching process.

To the calling information processes, the information registry appears to be hosting an INFORMATION COLLECTION for the subject area with COMPLETE SCOPE and CORE COVERAGE that supports the REFERENCE USAGE role.

# Consequences

# Benefits:

+   • The information registry is able to create a read-only information collection with complete scope and core coverage, with very little disruption to the original source systems.

# Liabilities:

+   • The information registry creates the combined view of an information entry on demand. If an information entry is requested many times, it may be more efficient to use the GOLDEN REFERENCE pattern, which creates the combined view once and stores it.

The information registry typically stores only the CORE COVERAGE attributes because they are all that is necessary to do the matching. It is possible to extend the coverage of the attributes that the information registry holds. This creates a richer set of information that can be returned on the registry’s information services, but may increase the synchronization traffic between the source systems and in the information registry.

# Example Resolved

MCHS Trading implements an information registry for its customer details as a first step to having a consolidated master copy of its customer details. This information registry was used to identify how many individual customers it has and the channels each uses.

However, ultimately MCHS Trading wants to be able to manage customer details in a centralized manner and so it moves to the SYNCHRONIZED MASTER solution.

# Related Patterns

An information registry requires special matching technology to implement the dynamic combining of records. As such, it is typically implemented in an INFORMATION ASSET HUB that has the registry processing built in. The INFORMATION ASSET pattern provides more details on this type of information.