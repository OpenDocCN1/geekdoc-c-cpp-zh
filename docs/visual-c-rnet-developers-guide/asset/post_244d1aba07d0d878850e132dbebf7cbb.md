
| Function Name | Description |
|---|---|
| DuplicateToken | Creates a copy of an existing token. Using this technique allows you to create a new token that varies from an existing token by one or two privileges. |
| DuplicateTokenEx | Creates a duplicate of a token. This function allows you to create either a primary or impersonation token. You can set access rights to the new token as part of the duplication call. |
| GetAuditedPermissionsFromAcl | Returns a list of ACL entries that result in an audit log entry for the specified trustee. These include ACL entries that affect the trustee as well as groups to which the trustee belongs. You get a complete list of all audit generating access events, not just those associated with the trustee. Windows returns the audited access in an ACCESS_MASK data structure. |
| GetEffectiveRightsFromAcl | Returns a list of ACL entries that list the effective rights for the specified trustee. Windows returns the effective rights in an ACCESS_MASK data structure. |
| GetExplicitEntriesFromAcl | Returns an array of EXPLICIT_ACCESS data structures that define the level of access each ACE within an ACL grants the trustee. The data structure provides information like the access mode, access rights, and inheritance setting for each ACE. |
| GetTokenInformation | Returns a data structure containing complete information about the access token. This includes the token's user, groups that appear within the token, the owner of the token, the impersonation level, and statistics associated with the token. |
| GetTrusteeForm | Returns a constant from one of the TRUSTEE_FORM enumeration values for a trustee. In most cases, the constants indicate whether the trustee is a name, a SID, or an object. |
| GetTrusteeName | Returns the name associated with a name trustee. If the TRUSTEE data structure that you provide is for a SID or object, Windows returns a NULL value. |
| GetTrusteeType | Returns a constant from one of the TRUSTEE_TYPE enumeration values for a trustee. In most cases, the constants indicate whether the trustee is a user, group, domain, or alias. There are also values to show deleted or invalid trustees. |
| IsTokenRestricted | Detects whether the access token contains one or more restricting SIDs. |
| LookupPrivilegeDisplayName | Converts a privilege name listed in WINNT.H to human readable form. For example, SE_REMOTE_SHUTDOWN_NAME might convert to "Force |
| LookupPrivilegeName | Allows you to convert a privilege name specified by a LUID to one of the constant forms listed in WINNT.H. |
| LookupPrivilegeValue | Allows you to convert a privilege name as listed in WINNT.H to a LUID. |
| OpenProcessToken | Opens a token associated with a process (application). As with a file, you need to specify a level of access to the token. For example, the TOKEN_ALL_ACCESS constant gives you complete access to the token. |
| OpenThreadToken | Opens a token associated with a thread within an application. As with a process token, you need to request a specific level of access when making the request. |
| SetEntriesInAcl | Creates a new ACL by merging new access control or audit control information into an existing ACL. You can use this function to create an entirely new ACL using the ACL creation function, BuildExplicitAccessWithName. |
| SetThreadToken | Used mainly to implement impersonation within a thread. Use this function to give different rights to a single thread within an application. This allows the thread to perform tasks that the user may not have the rights to perform. |
| SetTokenInformation | Sets the information contained within an access token. Before you can set the information within the token, you have to have the required access rights. The three data structures associated with this function allow you to adjust owner, primary group, and DACL information. |

Normally, you'll never work with SIDs directly. The reason is that you can address users by their login name and make your code both easier to debug and understand. However, there are certain situations when you'll want to work with SIDs. The most important of these situations is when you're dealing with common SIDs like the one for the World, which has a SID of S-1-1-0. The SID for the World always remains the same, but the name for the World could change from country to country. Always refer to common, universal SIDs by their SID rather than a common name. With this in mind, you'll want to know about the SID-related functions for those times you want to work with common SIDs. Table 15-4 contains a list of SID-related functions.

## Table 15-4

| Function Name | Description |
|---|---|
| AllocateAndInitializeSid | Creates and initializes a SID with up to eight subauthorities. |
| ConvertSidToStringSid | Converts a SID to a string in human-readable format. This format consists of values in the form S-R-I-SA, where S designates the string as a SID, R is the revision level, I is the identifier authority value, and SA is one or more subauthority values. Note that the dashes between SID values are always part of the string. |
| ConvertStringSidToSid | Converts a specially formatted string into a SID. |
| CopySid | Creates a duplicate of an existing SID. |
| EqualPrefixSid | Compares two SID prefixes for equality. A SID prefix is the SID value minus the last subauthority value. This test is useful for detecting two SIDs in the same domain. |
| EqualSid | Compares two SIDs for equality in their entirety. |
| FreeSid | Deallocates the memory used by a SID previously created using the AllocateAndInitializeSid function. |
| GetLengthSid | Returns the length of a SID in bytes. |
| GetSidIdentifierAuthority | Returns a pointer to a SID_IDENTIFIER_AUTHORITY data structure that contains an array of six bytes that specify the SID's top-level authority. Predefined authorities include NULL (0), local (1), world (2), creator (3), and Windows NT & Windows 2000 (5). |
| GetSidLengthRequired | Returns the length of a buffer required to hold a SID structure with a specified number of subauthorities. |
| GetSidSubAuthority | Returns the address of a specific subauthority within a SID structure. The subauthority is a relative identifier (RID). |
| GetSidSubAuthorityCount | Returns the address of a field used to hold the number of subauthorities within the SID. Use this address to determine the number of subauthorities within the SID. |
| InitializeSid | Sets the identifier authority of a SID structure to a known value using a SID_IDENTIFIER_AUTHORITY data structure. Subauthority values aren't set using this function. Use the AllocateAndInitializeSid function to initialize a SID completely. |
| IsValidSid | Determines the validity of a SID structure's contents. This function checks the revision number and ensures the number of sub-authorities doesn't exceed the maximum value. |
| LookupAccountName | Retrieves the SID (and accompanying data) for a specific account. You must supply an account and system name. |
| LookupAccountSid | Retrieves the name and machine associated with a given SID. It also returns the name of the SID's first domain. |

Security isn't this one-sided. Once Windows determines the rights a user or other object has, it must match those rights to the access requirements of the system resource. This means working with security descriptors. A security descriptor is a lock on the object or other system resource. The key (access token) fits the lock or it doesn't. Windows grants or denies access when the key fits the lock. Table 15-5 is an overview of the security descriptor API functions.

## Table 15-5

| Function Name | Description |
|---|---|
| ConvertSecurityDescriptorToStringSecurityDescriptor | Converts a security descriptor to string format. Flags determine the level of information returned in the string. A complete string contains the owner SID, the group SID, a DACL flag list using coded letters, a SACL flag list using coded letters, and a series of ACE entries. |
| ConvertStringSecurityDescriptorToSecurityDescriptor | Converts a specially formatted string into a security descriptor. |
| GetNamedSecurityInfo | Returns the security descriptor for the named object provided as input. Flags determine what kind of information to retrieve. |
| GetSecurityDescriptorControl | Returns the security descriptor control information and revision number for the security descriptor structure provided as input. |
| GetSecurityInfo | Returns the security descriptor for an object specified using an object handle. Windows 2000 provides flags that determine which security descriptor entries to retrieve. |
| SetNamedSecurityInfo | Modifies the security descriptor information for an object specified by name. |
| SetSecurityDescriptorControl | Modifies the control bits of a security descriptor. Functions related to this one include SetSecurityDescriptorDacl, which allows you to set other control bits of the security descriptor. |
| SetSecurityInfo | Modifies the owner, group, SACL, or DACL within the security descriptor for an object. Each information type requires a separate data structure. Flags to |
