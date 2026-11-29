

| Function Name | Description |
|---|---|
| WlxWkstaLockedSAS | Called when a SAS occurs when the workstation is locked (even if a user is logged into the system). |

## Network Provider API

There are many network provider types, and talking about all of them would be outside the scope of this book. However, we can talk about a credential manager provider. The main reason you'd implement a credential manager is to add checks of the user's credentials beyond those performed by network-specific providers, such as the ones used to access Windows 2000.

Full-fledged network providers perform several tasks, including device redirection, resource enumeration, connection-related activities, administrative functions, and credential checks. You'll implement a credential manager as a DLL. A credential manager only needs to export two functions as shown in the list that follows.

- **NPLogonNotify()** Windows calls this function to notify the credential manager of a logon event. The credential manager supplies the MPR with a logon script.
- **NPPasswordChangeNotify()** This function notifies the credential manager of a change in authentication information. Information provided as input includes the username and password. The credential manager replies with any of a number of responses, including WN_SUCCESS, which signifies a successful authentication update.

## LSA Authentication

The Logical Security Authority (LSA) and GINA work hand-in-hand. The functions provided by this part of the security API allow GINA to verify users' identities and log them into the system. LSA connects to many areas of the system. For example, all Security Support Providers (SSPs) work with LSA and use it as a conduit when working with GINA. In short, LSA is really glue code that holds many of the security elements in Windows 2000 together. We'll talk about functions with a direct relation to GINA in this section. Table 15-2 contains a list of the functions that you can call within a GINA.DLL.

| Function Name | Description |
|---|---|
| LsaRegisterLogonProcess | Verifies the caller is a legitimate logon application after connecting to the LSA server. |
| LsaLogonUser | Verifies the identity of a user. If the user authentication information is valid, then LSA creates a new user session and returns an access token. |
| LsaLookupAuthenticationPackage | Returns the identifier for an authentication package. |
| LsaFreeReturnBuffer | Frees the memory used by a buffer. |
| LsaCallAuthenticationPackage | Allows a logon application to communicate with an authentication package. You'll use this function to run dispatch routines provided by the authentication package. |
| LsaDeregisterLogonProcess | Deletes a logon application context. Call this function after the application runs and doesn't require access to system resources. |
| LsaConnectUntrusted | Creates an untrusted connection to the LSA server. The untrusted connection has limited rights on the LSA server. |

## Understanding the Windows Security API

The Windows security API is vast and performs many functions within the operating system and the applications it supports. We're going to talk about two essential topics in this portion of the chapter.

The first section is an overview of the security API from a programmer's perspective. While users may be faintly aware that there's a security API, they're unlikely to use it or even care that it exists. As a programmer, you need to be very aware of this part of Windows 2000 and know how to use the various API calls to make your applications secure.

The computer industry is constantly creating new APIs. A new security API relies on biometrics, the use of human body elements such as the iris and fingerprints, for identification purposes. The Biometrics API (BAPI) allows programmers to embed biometric technology into applications. A consortium of vendors including IBM, Compaq, IO Software, Microsoft, Sony, Toshiba, and Novell originated BAPI. Learn more about BAPI at the IO Software Web Site (http://www.iosoftware.com/). You can download an overview, general information, technical information, and the BAPI Software Development Kit (SDK). Just think that all of these APIs are vendor-specific, you can also find a biometrics standards Web site at the Biometrics Consortium Web site (http://www.biometrics.org/).

The second section highlights the cryptography API. This API allows you to encrypt and decrypt messages under Windows 2000. It provides the built-in cryptography support used by many applications. Of course, you can also buy third party alternatives.

## Windows 2000 Security API Overview

The Windows security API is large and cumbersome in some respects. Let's begin with the user end of the picture. It's important to understand that the user's access is limited to the combination of groups and individual rights that the administrator assigns. However, most of the configuration options available to the administrator affect Windows as a whole, not your particular application. If you want the administrator to set user level access for your application in particular, then you need to provide the ability to set individual user access for each object or task your application provides.

User level access depends on a security ID (SID). When the user first logs into the system, Windows assigns an access token to the user and places the user's SID (stored on the domain controller or other security database) within it. The user object carries both the access token and the SID around for the duration of the session. An access token also contains both a DACL and an SACL. The combination of ACLs and SID within the access token is a key that allows the user access to certain system resources. Table 15-3 contains a list of the various API functions that you'll commonly use to change the user's access token. This list provides only an overview, and not a detailed description, of each API function.

**Note** The tables in this section don't provide a complete list of all of the functions in the security API. Functions were chosen because they're unique, new, modified, or a representative example of a larger group of functions within Windows 2000. You'll use these functions most often to secure your applications.

## Table 15-3:

| Function Name | Description |
| :--- | :--- |
| AdjustTokenGroups | Allows you to adjust one or more group flags that control group usage within the access token. For example, you can use this function to replace the group's owner. |
| AdjustTokenPrivileges | Allows you to adjust one or more privileges within the access token. This function enables or disables an existing privilege; you can't add or delete privileges from the access token. |
| AllocateLocallyUniqueId | Creates a new LUID. The LUID is unique only for the current computer session on a particular computer. Unlike a GUID, a LUID is temporary. |
| BuildExplicitAccessWithName | Creates an EXPLICIT_ACCESS data structure for the named trustee. This data structure defines the trustee's ACL information. Use this data structure with API functions like SetEntriesInAcl to define a trustee's access level to objects. The EXPLICIT_ACCESS data structure can affect either the SACL or DACL data depending on the access mode you set for it. |
| BuildTrusteeWithName | Creates a TRUSTEE data structure used to identify a specific trustee. You supply a trustee name and Windows fills the other data structure elements with default values. You'll need to modify the data structure before using it. |
| BuildTrusteeWithSid | Creates a TRUSTEE data structure that relies on a SID, rather than a trustee name. Windows modifies the default data structure values appropriately. |
| CheckTokenMembership | Determines whether a SID appears within an access token. This can help you to determine if a user or process belongs to a particular group. |
| CreateRestrictedToken | Creates a duplicate of an existing token. The new token will have only a subset of the rights within the existing token. You can't use this function to add new rights to the resulting token. |

