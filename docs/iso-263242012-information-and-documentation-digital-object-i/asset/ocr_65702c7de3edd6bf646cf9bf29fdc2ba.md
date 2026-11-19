# 3.11 persistent

existence, and ability to be used in services outside the direct control of the issuing assigner, without a stated time limit

# 3.12 referent

particular object (3.9) identified by a DOI name (3.4)

# 3.13 registrant

person or organization that has requested and received the registration of a particular DOI name (3.4)

# 3.14 registrant code

unique string assigned to a registrant, forming part of the prefix element of the DOI syntax (3.5) but having no other implied meaning

# 3.15 resolution

process of submitting a DOI name (3.4) to a network service and receiving in return one or more pieces of current information related to the identified object such as metadata or a location (URL) of the object or of metadata

# 3.16 unique identification

specification by a DOI name (3.4) of one and only one referent (3.12)

# 4 DOI name

# 4.1 Syntax

# 4.1.1 General characteristics

The DOI syntax shall be made up of a DOI prefix and a DOI suffix separated by a forward slash.

There is no defined limit on the length of the DOI name, or of the DOI prefix or DOI suffix.

The DOI name is case-insensitive and can incorporate any printable characters from the legal graphic characters of Unicode. Further constraints on character usage (e.g. use of language-specific alphanumeric characters) can be defined for an application by the ISO 26324 Registration Authority.

The combination of a unique DOI prefix (assigned to a particular DOI registrant) and a unique DOI suffix (provided by that registrant for a specific object) is unique, and so allows the de-centralized allocation of DOI names.

The DOI name is an opaque string for the purposes of the DOI system. No definitive information may be inferred from the specific character string of a DOI name. In particular, the inclusion in a DOI name of any registrant code allocated to a specific registrant does not provide evidence of the ownership of rights or current management responsibility of any intellectual property in the referent. Such information may be asserted in the associated metadata.