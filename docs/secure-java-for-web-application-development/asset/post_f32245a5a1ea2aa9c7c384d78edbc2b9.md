
### 8.2.2.7 SHA

The secure hash algorithm (SHA) is the set of hash functions designed by the NSA. There are three SHA algorithms known as SHA-0, SHA-1, and SHA-2, respectively. SHA-1 is the most popular hash function among the SHA algorithms and is the most widely adopted in commercial products. There have been some weaknesses discovered in SHA-1, which prompted the creation of a much stronger SHA-2, and a SHA-3 is also under development and will be chosen based on a competition somewhere between 2008 and 2012.

The SHA-0 was published as a specification by NIST in the year 1993. This was superseded in 1995, by SHA-1, which corrected some of the flaws of SHA-0. SHA-1 and SHA-0 generated a 160-bit hash value (message digest) from a variable-length message or file.

SHA-2 was created to overcome the weaknesses of SHA-1. This consists of the SHA-224, SHA-256, SHA-384, and SHA-512 algorithms, where the lengths of the message digests are expressed in the numbers succeeding the word SHA. The NSA has recommended that the use of SHA-1 be discontinued because of a known flaw in the algorithm. The NSA has mandated a move to SHA-2 for all government information by the year 2010.

## 8.2.3 Implementation Implications of Encryption in Web Applications

In the current world of Web application development, there are several implementations of cryptography that are in existence. Organizations and developers have taken note of the fact that the cryptography is one of the most effective means of protection of data and have implemented certain measures for achieving the same. However, there have been several problems in the implementation of cryptography in Web applications, mostly caused by lack of awareness and, in some cases, negligence and a lack of a strong culture of security in the organization developing the Web application. We shall delve into some examples of the inappropriate implementations of cryptography in Web applications and highlight the reasons for their failure and the remedies for these implementations. They are as follows:

- Homegrown crypto
- Weak ciphers
- Insecure implementation—strong ciphers
- Weak or nonexistent transport layer security

### 8.2.3.1 Homegrown Crypto

This is one of the main reasons for insecure cryptographic implementation of cryptography in Web applications. Several Web application developers believe that they are able to develop “algorithms” that are capable of protecting sensitive information, with the least amount of performance overhead—for instance, using a scheme of subtraction and multiplication of each digit of a credit card number to provide the ciphertext and performing the same basic arithmetic operations in reverse. While such attempts are not only laughable because of their sheer simplicity, they also lull an organization into a false sense of security as they perceive their sensitive information to be safely unreachable, while it is mostly the contrary that is the case. Industry-standard encryption algorithms like AES and Triple DES are industry standard for a reason. They have been tested extensively by some of the most advanced cryptanalysts and knowledgeable members of the industry at large and only after several years of testing have they been named as algorithms fit for use to protect sensitive and classified information.

Several application vendors also claim that their application employs a “proprietary encryption methodology” that is too secret to reveal and insist that is quite fortified against any attacks. It is advisable for organizations and individuals to stay away from such claims, if they are serious about protecting their sensitive information, because as we have already seen, encryption algorithms are most effective when their mechanism is open to the public domain. The only element of secret in an encryption algorithm is the key. These proprietary encryption algorithms usually consist of simple substitution and transposition of data protected, which is untested and unverified by any organization, governmental or otherwise.

### 8.2.3.2 Weak Ciphers

We have discussed, during the course of the chapter, encryption keys and hash functions being broken. Once an algorithm is broken by some of the cryptographic attacks, especially the brute-force attack, it is considered broken; ergo, it is unsafe for use in a commercial environment to protect sensitive information. However, in several situations, weak ciphers continue to be used by Web application developers, unaware of the potential danger of continued use of the encryption algorithm or hash function. The most important example of this would be the MD5, which is still a very popular hash function used for protection of user passwords and also used extensively for SSL certificates to provide message integrity. The MD5 has been proven insecure and has been broken by collision attacks performed against it. Another classic instance of a weak algorithm would be the use of the RC4, a flavor of which is still used to protect wireless networks with the WEP. The WEP has been labeled as a nonsecure wireless network implementation, and users have been encouraged to move on to WPA. Web application developers should take cognizance of the fact that weak algorithms like DES, MD5, RC4, and SHA-1 should not be used in mission-critical Web applications processing and storing sensitive information.

### 8.2.3.3 Insecure Implementation of Strong Ciphers

Encryption of data using strong ciphers is usually the easier part of the implementation of cryptography in protecting sensitive information. The tougher part is to maintain confidentiality of the key and the encrypted data after it is stored in a file or database. Key management is one of the most important but oft-ignored aspects of cryptography. This is so at the organization’s peril. Key management includes the secure generation, storage, transport, revocation, and replacement of keys. Keys are the most secret aspect of any cryptosystem, and weak keys based on easily guessable passwords or pass phrases are often used as keys to protect data. Keys are transported as unencrypted network traffic, thereby making it opportune for an attacker to sniff the traffic and make hay with the key. Keys are also stored in the most improper locations and in a nonsecure manner, ensuring that any confidentiality provided to the data encrypted with even the strongest of encryption algorithms is rendered useless because of ineffective key management.

### 8.2.3.4 Weak or Nonexistent Transport Layer Security

An organization interested in protecting data at rest cannot afford to ignore transport layer security. Transport layer security is the process of encrypting data in transit. One of the best practices for Web application cryptography is to store encryption keys in a system that is separate from the Web/application server. This results in the application accessing the encryption keys over a network. Encryption keys are transported over a network for an application to access these keys for encrypting and decrypting data. If the network link for the transport of keys is unencrypted, an attacker capturing network traffic has access to the encryption keys, which may result in the unauthorized disclosure of the encrypted sensitive information. This renders the encryption of sensitive data ineffective. This is analogous to locking the keys of a high-security vault with a complex key and leaving the same key under the floor mat. Keys need to be transmitted or exchanged over an encrypted link that requires transport layer security implemented for not only the user access to the Web application but also the exchange of keys and other critical information.

## 8.2.4 Key Management—Principles and Practical Implementation

Encryption of data is one part of the challenge of data protection. Most security experts in the world agree that this is a small piece of the larger puzzle of data protection that has been completed with the use of encryption to protect data; the greater puzzle to solve is the issue of key management. Key management is one of the most critical aspects of the entire data protection sphere. It is essential that the keys used for the protection of stored data are also subject to certain security controls. Key management encompasses several activities relating to the security practices involving the encryption keys used to protect the sensitive data in an application:

- General guidelines for key usage
- Generation of keys
- Storage of keys
- Transport of keys
- Period of key usage
- Revocation of key

### 8.2.4.1 General Guidelines for Key Usage

The following are some of the general guidelines for the usage of encryption keys:

- A single key should be used for one purpose only. The same key should not be used for multiple purposes and tasks. The use of the same key for multiple purposes will reduce the security provided by either of the purposes the key is used for.
- If the key used for a single purpose is compromised, then the damage that is done is also limited. For instance, if a key used to encrypt sensitive information that is stored is also used to encrypt information during transmission, then the damage could be greater if the key is compromised.
- There should be a key permit to encrypt the data and another key to encrypt the key that is used to encrypt the data. The key used to encrypt the data is the DEK, or the *data encrypting key*, and the key used to encrypt the key is called the *KEK*, or the *key encrypting key*.
- The DEK and KEK need to be stored in two separate locations to ensure that an attacker gaining access to the database does not gain access to the keys protecting the sensitive data as well. It is usually advised that the DEK (used to protect information in the database) is stored in a separate system and the KEK is stored in the database. This way, even if an attacker gains access to the key-encrypting key, he or she does not gain access to the DEK and, consequently, the cleartext of the data protected by the DEK. It must be noted that
