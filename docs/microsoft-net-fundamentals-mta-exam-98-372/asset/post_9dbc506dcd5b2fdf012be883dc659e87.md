
There are two basic parts of the access control model:

- Access tokens: when a user logs on, the system authenticates the user's account name and password. If the logon is successful, the system creates an access token. Every process executed on behalf of this user will have a copy of this access token. The access token contains security identifiers that identify the user's account and any group accounts to which the user belongs. The token also contains a list of the privileges held by the user or the user's groups. The system uses this information to identify the user when a process tries to access a securable object or perform a task that requires privileges.
- Security descriptors: a security descriptor identifies the object's owner and the object's access control list (ACL). The ACL contain information about the users allowed or denied access to the object.

The FileStream, Directory, and File classes provide a GetAccessControl method that returns a value of the type FileSecurity.

```csharp
var stream = File.Open(
    "TestFile.txt", FileMode.Open);
var fileSecurity = stream.GetAccessControl();
```

The FileSecurity object can be used to retrieve the access control list for the specified resource. The GetAccessRules method of the FileSecurity class gets a collection of the access rules associated with the specified security identifier.

```csharp
fileSecurity.GetAccessRules(true, true, typeof(NTAccount))
```

The GetAccessRules method takes three parameters. The first parameter specifies whether to include the access rules explicit set to the object. The second parameter specifies whether to include inherited access rules, and the third parameter specifies whether the type of the security identifier for which to retrieve access rules is of type SecurityIdentifier or the type NTAccount. The type NTAccount as specified in the previous line of code represents a user or group account.

The return value of GetAccessRules method is a collection of access rules such as the FileSystemAccessRule. The FileSystemAccessRule defines the access rules for a file or directory. Following are some of the properties of the FileSystemAccess class that you can use to determine who has what rights on a file or directory:

- AccessControlType: Specifies whether access is allowed or denied.
- IdentityReference: Identity of the user to which the access rule apply.
- FileSystemRights: Specifies the access rights associated with the rule.

The following code shows how to iterate over the access rule collection and display the access right for a given var:

```csharp
foreach (var item in
    fileSecurity.GetAccessRules(
    true, true, typeof(NTAccount)))
{
    var rule = item as
    FileSystemAccessRule;
    Console.WriteLine(
    "Identity Reference : {0}",
    rule.IdentityReference.Value);
    Console.WriteLine(
    "Access Control Type: {0}",
    rule.AccessControlType);
    Console.WriteLine(
    "File System Rights : {0}\n",
    rule.FileSystemRights);
}
```

## SKILL SUMMARY

## IN THIS LESSON YOU LEARNED:

- The System.Security namespace contains classes that represent the .NET Framework security system. The namespace provides classes for authentication, access control, and for cryptography service among other things.
- Authentication refers to the process of obtaining credentials from a user and verifying his or her identity. After an identity has been authenticated, it can be authorized to use various resources. Authorization refers to granting rights based on that identity.
- The System.Security.Cryptography namespace provides various classes that provide cryptography services, including encryption and decryption of data, hashing, random number generation, and message authentication.
- In the secret-key encryption technique, both sender and receiver of the message share a secret encryption key. The sender encrypts the message before sending it across and the receiver uses the same key to decrypt the message.
- Public-key encryption uses a set of two keys: a public key and a private key. The data encrypted using a public key can only be decrypted using the corresponding private key. Additionally, the data signed by a private key can be verified only by the corresponding public key.
- Code access security is a security mechanism provided by the .NET Framework to manage what a code running on a computer system is allowed to do. Code access security can protect a computer from getting harmed by running code from the untrusted sources or to help prevent trusted code from accidentally compromising security.

## Knowledge Assessment

### Fill in the Blank

Complete the following sentences by writing the correct word or words in the blanks provided.

- 1. ______ refers to the process of obtaining credentials from a user and verifying his or her identity.
- 2. ______ is the process of determining whether an authenticated identity is allowed to perform a requested action.
- 3. The ______ encryption technique uses a set of two distinct keys that are cryptographically paired.
- 4. The code classified as ______ cannot do anything that is security-sensitive. This code cannot call any unsafe code or any code that is classified as security-critical.
- 5. Role-based security revolves around two interfaces: ______ and ______.
- 6. The ______ method of the WindowsPrincipal object can be used to determine whether the current user is in a specific windows group.
- 7. The secret-key encryption is also known as ______ encryption because the same key is used for both encryption and decryption.
- 8. The ______ class implements a public-key cryptography algorithm based on the RSA algorithm and allows both encryption and signing.
- 9. ______ refer to the actions that code is allowed to or not allowed to perform.
- 10. The ______ namespace defines the classes that specify the permissions you can apply to an assembly declaratively or programmatically.

### Multiple Choice

Circle the letter that corresponds to the best answer.

1. Your application requires the user to be in the Domain Admins group in order to activate certain functions. Which .NET security feature should you use to ensure that the user is in this group?
- a. Code access security
- b. Role-based security
- c. Encryption
- d. Type safety

2. You are developing a program that implements role-based security. You need to check a user for membership in the Windows groups. Which of the following methods should you use to accomplish your requirements?
- a. WindowsPrincipal.IsInRole method
- b. WindowsIdentity.GetCurrent method
- c. WindowsIdentity.Impersonate method
- d. PrincipalPermission.IsSubsetOf method

3. You are developing a program that implements role-based security. You need to determine whether the user belongs to a custom Windows user group that has a specified name. Which form of the WindowsPrincipal.IsInRole method should you use?
- a. IsInRole(Int32)
- b. IsInRole(SecurityIdentifier)
- c. IsInRole(string)
- d. IsInRole(WindowsBuiltInRole)

4. You are developing a C# application that needs to use secret-key encryption. You need to provide the highest-level of encryption that is compliant with the US Federal Information Processing Standards (FIPS). Which cryptography class should you use?
- a. RijndaelManaged
- b. AesManaged
- c. TripleDESCryptoServiceProvider
- d. DSACryptoServiceProvider

5. You are developing a C# application that needs to use public-key encryption and digital signing. You need to use an algorithm that provide highest-level of encryption and allow both encryption and signing. Which cryptography class should you use?
- a. AesManaged
- b. RSACryptoServiceProvider
- c. DSACryptoServiceProvider
- d. TripleDESCryptoServiceProvider

6. You are developing a C# application that uses the RSACryptoServiceProvider class. You need to provide the public key information but protect the private key. What should you do to accomplish this requirement?
- a. Call the ExportParameters method with a parameter value of false.
- b. Call the ExportParameters method with a parameter value of true.
- c. Call the Encrypt method with a parameter value of true.
- d. Call the Encrypt method with a parameter value of false.

7. You are developing a C# application that uses a variable named asm of the type Assembly. You check that the value of the expression, asm.IsFullyTrusted is false. Which of the following statements are true for the assembly? (Choose all that apply)
- a. The assembly is fully trusted
- b. The assembly is partially trusted
