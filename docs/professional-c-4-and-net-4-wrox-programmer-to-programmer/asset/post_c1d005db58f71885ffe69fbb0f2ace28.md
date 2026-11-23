
encrypted using a public key can be decrypted with the corresponding private key. This also works the other way around: something encrypted using a private key can be decrypted by using the corresponding public key, but not the private key.

Public and private keys are always created as a pair. The public key can be made available to everybody, and it can even be put on a web site, but the private key must be safely locked away. Following are some examples where these public and private keys are used to explain encryption.

If Alice sends a message to Bob (see Figure 21-2), and Alice wants to make sure that no one else but Bob can read the message, she uses Bob’s public key. The message is encrypted using Bob’s public key. Bob opens the message and can decrypt it using his secretly stored private key. This key exchange guarantees that no one but Bob can read Alice’s message.

![](img/70ec1e507fa16a933b9a183760a019c9_614_0.png)

## FIGURE 21-2

There is one problem left: Bob can’t be sure that the mail comes from Alice. Eve can use Bob’s public key to encrypt messages sent to Bob and pretend to be Alice. We can extend this principle using public/private keys. Let’s start again with Alice sending a message to Bob. Before Alice encrypts the message using Bob’s public key, she adds her signature and encrypts the signature using her own private key. Then she encrypts the mail using Bob’s public key. Therefore, it is guaranteed that no one else but Bob can read the mail. When Bob decrypts the message, he detects an encrypted signature. The signature can be decrypted using Alice’s public key. For Bob, it is not a problem to access Alice’s public key because the key is public. After decrypting the signature, Bob can be sure that it was Alice who sent the message.

The encryption and decryption algorithms using symmetric keys are a lot faster than those using asymmetric keys. The problem with symmetric keys is that the keys must be exchanged in a safe manner. With network communication, one way to do this is by using asymmetric keys first for the key exchange and then symmetric keys for encryption of the data that is sent across the wire.

With the .NET Framework, you find classes for encryption in the namespace System.Security.Cryptography. Several symmetric and asymmetric algorithms are implemented. You can find algorithm classes for many different purposes. Some of the classes added in .NET 3.5 have a cng prefix or suffix. Cng is short for Cryptography Next Generation, which can be used since Windows Vista and Windows Server 2008. This API makes it possible to write a program independently of the algorithm by using a provider-based model. If you are targeting Windows Server 2003 as well, you need to pay attention to what encryption classes to use.

The following table lists encryption classes from the namespace System.Security.Cryptography and their purposes. The classes without a Cng, Managed, or CryptoServiceProvider suffix are abstract base classes, such as MD5. The Managed suffix means that this algorithm is implemented with managed code; other classes might wrap native Windows API calls. The suffix CryptoServiceProvider is used with classes that implement the abstract base class. The Cng suffix is used with classes that make use of the new Cryptography CNG API.

| CATEGORY | CLASSES | DESCRIPTION |
| :--- | :--- | :--- |
| Hash | MD5, MD5Cng<br>SHA1, SHA1Managed,<br>SHA1Cng<br>SHA256, SHA256Managed,<br>SHA2Cng<br>SHA384, SHA384Managed,<br>SHA384Cng<br>SHA512, SHA512Managed,<br>SHA512Cng | The purpose of hash algorithms is to create a fixed-length hash value from binary strings of arbitrary length. These algorithms are used with digital signatures and for data integrity. If the same binary string is hashed again, the same hash result is returned.<br><br>MD5 (Message Digest Algorithm 5) was developed at RSA Laboratories and is faster than SHA1. SHA1 is stronger against brute force attacks. The SHA algorithms were designed by the National Security Agency (NSA). MD5 uses a 128-bit hash size; SHA1 generates a 160-bit hash size. SHA256 is the strongest hash size in the name: SHA512 is the strongest of these algorithms; with a hash size of 512 bits; it is also the slowest. |
| Symmetric | DES, DESCryptoServiceProvider<br>TripleDES,<br>TripleDESCryptoServiceProvider<br>Aes, AesCryptoServiceProvider,<br>AesManaged<br>RC2, RC2CryptoServiceProvider<br>Rijndael, RijndaelManaged | Symmetric key algorithms use the same key for encryption and decryption of data. DES (Data Encryption Standard) is now considered insecure because it uses just 56 bits for the key size and can be broken in less than 24 hours. Triple-DES uses three consecutive DES and has a key length of 168 bits, but the effective DES key length has only 112 bits.<br><br>AES (Advanced Encryption Standard) has a key size of 128, 192, or 256 bits. Rijndael is very similar to AES; it just has more options with the key size. AES is an asymmetric standard adopted by the U.S. government. |
| Asymmetric | DSA, DSACryptoServiceProvider<br>ECDsa, ECDsaCng<br>ECDiffieHellman,<br>ECDiffieHellmanCng<br>RSA, RSACryptoServiceProvider | Asymmetric algorithms use different keys for encryption and decryption. RSA (Rivest, Shamir, Adleman) was the first algorithm used for signing as well as encryption. This algorithm is widely used in e-commerce protocols. DSA (Digital Signature Algorithm) was proposed by the U.S. Federal Government standard for digital signatures. ECDSA (Elliptic Curve DSA) and ECDiffieHellman use algorithms based on elliptic curve groups. These algorithms are more secure with shorter key sizes. For example, having a key size of 1024 bits for DSA is similar in security to 160 bits for ECDSA. As a result, ECDSA is much faster. ECDiffieHellman is an algorithm used to exchange private keys in a secure way over a public channel. |

Let's get into examples of how these algorithms can be used programmatically.

## Signature

The first example demonstrates a signature using the ECDSA algorithm for signing. Alice creates a signature that is encrypted with her private key and can be accessed using her public key. This way, it is guaranteed that the signature is from Alice.

First, take a look at the major steps in the Main() method: Alice’s keys are created, and the string “alice” is signed and finally verified if the signature is really from Alice by using the public key. The message that is signed is converted to a byte array by using the Encoding class. To write the encrypted signature to the console, the byte array that contains the signature is converted to a string with the method Convert.ToBase64String().

> Never convert encrypted data to a string using the Encoding class. The Encoding class verifies and converts invalid values that are not allowed with Unicode, and thus converting the string back to a byte array yields a different result.

```
using System;
using System.Security.Cryptography;
using System.Text;

namespace Wrox.ProCSharp.Security
{
    class Program
    {
        internal static CngKey aliceKeySignature;
        internal static byte[] alicePubKeyBlob;

        static void Main()
        {
            CreateKeys();

            byte[] aliceData = Encoding.UTF8.GetBytes("alice");
            byte[] aliceSignature = CreateSignature(aliceData, aliceKeySignature);
            Console.WriteLine("Alice created signature: {0}",
                Convert.ToBase64String(aliceSignature));

            if (VerifySignature(aliceData, aliceSignature, alicePubKeyBlob))
            {
                Console.WriteLine("Alice signature verified successfully");
            }
        }
    }
}
```

Code snippet SigningDemo/Program.cs

CreateKeys() is the method that creates a new key pair for Alice. This key pair is stored in a static field, so it can be accessed from the other methods. The Create() method of CngKey gets the algorithm as an argument to define a key pair for the algorithm. With the Export() method, the public key of the key pair is exported. This public key can be given to Bob for the verification of the signature. Alice keeps the private key. Instead of creating a key pair with the CngKey class, you can open existing keys that are stored in the key store. Usually Alice would have a certificate containing a key pair in her private store, and the store could be accessed with CngKey.Open().

```
static void CreateKeys()
{
    aliceKeySignature = CngKey.Create(CngAlgorithm.ECDsaP256);
    alicePubKeyBlob = aliceKeySignature.Export(CngKeyBlobFormat.GenericPublicBlob);
}
```

With the key pair, Alice can create the signature using the ECDsaCng class. The constructor of this class receives the CngKey from Alice that contains both the public and private key. The private key is used, signing the data with the SignData() method.

```
static byte[] CreateSignature(byte[] data, CngKey key)
{
    var signingAlg = new ECDsaCng(key);
```
