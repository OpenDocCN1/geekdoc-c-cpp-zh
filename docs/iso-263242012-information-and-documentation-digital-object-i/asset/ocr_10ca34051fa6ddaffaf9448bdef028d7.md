# 4.1.2 DOI prefix

# 4.1.2.1 Elements

# 4.1.2.1.1 General

The DOI prefix shall be composed of a directory indicator followed by a registrant code. These two components shall be separated by a full stop (period).

# 4.1.2.1.2 Directory indicator

The directory indicator shall be “10”. The directory indicator distinguishes the entire set of character strings (prefix and suffix) as digital object identifiers within the resolution system.

# 4.1.2.1.3 Registrant code

The second element of the DOI prefix shall be the registrant code. The registrant code is a unique string assigned to a registrant.

**EXAMPLE 1**
10.1000    DOI prefix comprising a directory indicator “10” followed by registrant code “1000”.

The registrant code may be further divided into sub-elements for administrative convenience if desired. Each sub-element of the registrant code shall be preceded by a full stop. Such subdivision implies no hierarchical relationship; each registrant code, whether subdivided or not, has equal status in the DOI system. However a subdivided registrant code can have technical resolution implications. It is recommended that registrants consult the ISO 26324 Registration Authority for further information about assignment of registrant codes.

**EXAMPLE 2**
10.1000.10    DOI prefix in which the registrant code has a subdivision “10” (cf. Example 1).

# 4.1.2.2 Changes

Once a DOI name has been assigned it shall not be changed, regardless of any changes in the ownership or management of the referent.

NOTE:    The original registrant might no longer have any role in maintaining a DOI name and its associated records even though its registrant code remains a permanent element of that DOI name.

# 4.1.3 DOI suffix

The DOI suffix shall consist of a character string of any length chosen by the registrant. Each suffix shall be unique to the prefix element that precedes it. The unique suffix can be a sequential number, or it might incorporate an identifier generated from or based on another system used by the registrant, e.g. ISAN[5],[6], ISBN[1], ISRC[3], ISSN[2], ISTC[10], ISNI[11]; in such cases, a preferred construction for such a suffix can be specified, as in Example 2. See Annex A for further details.

**EXAMPLE 1**
10.1000/123456    DOI name with the DOI prefix “10.1000” and the DOI suffix “123456”.

**EXAMPLE 2**
10.1038/issn.1476-4687    DOI suffix using an ISSN. To construct a DOI suffix using an ISSN, precede the ISSN (including the hyphen) with the lowercase letters “issn” and a period, as in this hypothetical example of a DOI for the electronic version of “Nature”.