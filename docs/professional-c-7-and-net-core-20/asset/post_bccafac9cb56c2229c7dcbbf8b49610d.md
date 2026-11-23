
Type: http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name
Value type: http://www.w3.org/2001/XMLSchema#string
Value: THEROCHS/Christian

Subject: System.Security.Principal.WindowsIdentity
Issuer: AD AUTHORITY
Type: http://schemas.microsoft.com/ws/2008/06/identity/claims/primarysid
Value type: http://www.w3.org/2001/XMLSchema#string
Value: S-1-5-21-1413771511-313453878-1364686672-1001
Property: http://schemas.microsoft.com/ws/2008/06/identity/claims/
windowsSubAuthority NTAuthority

Subject: System.Security.Principal.WindowsIdentity
Issuer: AD AUTHORITY
Type: http://schemas.microsoft.com/ws/2008/06/identity/claims/groupsid
Value type: http://www.w3.org/2001/XMLSchema#string
Value: S-1-...
Property: http://schemas.microsoft.com/ws/2008/06/identity/claims/
windowsSubAuthority WorldAuthority

Subject: System.Security.Principal.WindowsIdentity
Issuer: AD AUTHORITY
Type: http://schemas.microsoft.com/ws/2005/05/identity/claims/denyonlysid
Value type: http://www.w3.org/2001/XMLSchema#string
Value: S-1-5-114
Property: http://schemas.microsoft.com/ws/2008/06/identity/claims/
windowsSubAuthority NTAuthority

...

You can add claims to a Windows identity from a claim provider. You can also add a claim from a simple client program, such as the age claim here:
`identity.AddClaim(new Claim("Age", "25"));`

Using claims from a program, it's just a matter to trust this claim. Is this claim true—the age 25? Claims can also be lies. Adding this claim from the client application, you can see that the issuer of this claim is the LOCAL AUTHORITY. Information from the AD AUTHORITY (the Active Directory) is more trustworthy, but here you need to trust the Active Directory system administrators.

The WindowsIdentity deriving from the base class ClaimsIdentity offers several methods checking for claims or retrieving specific claims. To test whether a claim is available, you can use the HasClaim method:
`bool hasName = identity.HasClaim(c => c.Type == ClaimTypes.Name);`

To retrieve specific claims, the method FindAll needs a predicate to define a match:
`var groupClaims = identity.FindAll(c => c.Type == ClaimTypes.GroupSid);`

> NOTE A claim type can be a simple string like the "Age" type used earlier. The ClaimType defines a list of known types such as Country, Email, Name, MobilePhone, UserData, Surname, PostalCode, and several more.

## ENCRYPTING DATA

Confidential data should be secured so that it cannot be read by unprivileged users. This is valid for both data that is sent across the network and stored data. You can encrypt such data with symmetric or asymmetric encryption keys.

With a symmetric key, you can use the same key for encryption and decryption. With asymmetric encryption, different keys are used for encryption and decryption: a public key and a private key. Something encrypted using a public key can be decrypted with the corresponding private key. This also works the other way around: Something encrypted using a private key can be decrypted by using the corresponding public key, but not the private key. It's practically impossible to calculate the private or public key from the other one.

Public and private keys are always created as a pair. The public key can be made available to everybody, and even put on a website, but the private key must be safely locked away. Following are some examples that demonstrate how public and private keys are used for encryption.

If Alice sends a message to Bob (see Figure 24-1), she wants to ensure that no one other than Bob can read the message, she uses Bob's public key. The message is encrypted using Bob's public key. Bob opens the message and can decrypt it using his secretly stored private key. This key exchange guarantees that only Bob can read Alice's message.

![](img/f39ef1cbdb002552be11a83e02969baf_788_0.png)

## FIGURE 24-1

There is one problem, however. Bob can't be sure that the mail comes from Alice. Eve can use Bob's public key to encrypt messages sent to Bob and pretend to be Alice. We can extend this principle using public/private keys. Let's start again with Alice sending a message to Bob. Before Alice encrypts the message using Bob's public key, she adds her signature and encrypts the signature using her own private key. Then she encrypts the mail using Bob's public key. Therefore, it is guaranteed that no one other than Bob can read the message. When Bob decrypts it, he detects an encrypted signature. The signature can be decrypted using Alice's public key. For Bob, it is not a problem to access Alice's public key because the key is public. After decrypting the signature, Bob can be sure that it was Alice who sent the message.

The encryption and decryption algorithms using symmetric keys are a lot faster than those using asymmetric keys. The problem with symmetric keys is that the keys must be exchanged in a safe manner. With network communication, one way to do this is by using asymmetric keys first for the key exchange and then symmetric keys for encryption of the data that is sent across the wire.

.NET contains classes for encryption in the namespace System.Security.Cryptography. Several symmetric and asymmetric algorithms are implemented. You can find algorithm classes for many different purposes. Some of the classes have a Cng prefix or suffix. CNG is short for Cryptography Next Generation, which is a newer version of the native Windows Crypto API. This API makes it possible to write a program independently of the algorithm by using a provider-based model.

The following table lists encryption classes and their purposes from the namespace System.Security.Cryptography. The classes without a Cng, Managed, or CryptoServiceProvider suffix are abstract base classes, such as MD5. The Managed suffix means that this algorithm is implemented with managed code; other classes might wrap native Windows API calls. The suffix CryptoServiceProvider is used with classes that implement the abstract base class. The Cng suffix is used with classes that make use of the new Cryptography CNG API.

| CATEGORY | CLASSES | DESCRIPTION |
| :--- | :--- | :--- |
| Hash | MD5 SHA1 SHA1Managed SHA256 SHA256Managed SHA256Cng SHA384 SHA384Managed SHA512 SHA512Managed | The purpose of hash algorithms is to create a fixed-length hash value from binary strings of arbitrary length. These algorithms are used with digital signatures and for data integrity. If the same binary string is hashed again, the same hash result is returned. MD5 (Message Digest Algorithm 5), developed at RSA Laboratories, is faster than SHA1. SHA1 is stronger than MD5 because it produces a larger hash. The SHA algorithms were designed by the National Security Agency (NSA). MD5 uses a 128-bit hash size; SHA1 uses 160 bits. The other SHA algorithms contain the hash size in the name. SHA512 is the strongest of these algorithms, with a hash size of 512 bits; it is also the slowest. |
| Symmetric | DES DESCryptoServiceProvider TripleDES TripleDESCryptoServiceProvider Aes AesCryptoServiceProvider AesManaged RC2 RC2CryptoServiceProvider Rijndael RijndaelManaged | Symmetric key algorithms use the same key for encryption and decryption of data. Data Encryption Standard (DES) is now considered insecure because it uses only 56 bits for the key size and can be broken in less than 24 hours. Triple-DES is the successor to DES and has key length of 168 bits, but the effective security provided is only 112 bits. Advanced Encryption Standard (AES) has a key size of 128, 192, or 256 bits. Rijndael is very similar to AES but offers more key size options. AES is an encryption standard adopted by the U.S. government. |
| Asymmetric | DSA DSACryptoServiceProvider ECDsa ECDsaCng ECDiffieHellman ECDiffieHellmanCng RSA RSACryptoServiceProvider RSACng | Asymmetric algorithms use different keys for encryption and decryption. The Rivest, Shamir, Adleman (RSA) algorithm was the first one used for signing as well as encryption. This algorithm is widely used in e-commerce protocols. RSACng is a class new with .NET 4.6 and .NET Core that is based on a Cryptography Next Generation (CNG) implementation. Digital Signature Algorithm (DSA) is a United States Federal Information Standard for Digital Signatures. Elliptic Curve DSA (ECDSA) and EC Diffie-Hellman use algorithms based on elliptic curve groups. These algorithms are more secure, with shorter key sizes. For example, having a key size of 1024 bits for DSA is similar in security to 160 bits for ECDSA. As a result, ECDSA is much faster. EC Diffie-Hellman is an algorithm used to exchange private keys in a secure way over a public channel. |

The following section includes some examples demonstrating how these algorithms can be used programmatically.

> > WARNING Be aware that all classes with the Cng pre- or postfix (belonging to Windows Cryptography Next Generation, CNG), are supported only on Windows. They do not run on Linux or Mac. These APIs throw a PlatformNotSupportedException on Linux.

## Creating and Verifying a Signature

The first example demonstrates a signature using the ECDSA algorithm, described in the preceding table, for signing. Alice creates a signature that is encrypted with her private key and can be accessed using her public key. This way, it is guaranteed that the signature is from Alice.

The sample application SigningDemo makes use of the following dependency and namespaces:

- Dependency
  - System.Security.Cryptography.Cng
