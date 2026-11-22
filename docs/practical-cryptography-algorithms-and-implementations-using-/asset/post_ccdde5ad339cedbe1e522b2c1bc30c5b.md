
two separate keys, where one key is kept secret from the external world, which is referred to as the private key, and another one is publicized, referred to as the public key. These keys are constructed in such a way that they involve mathematical relationships and build on employing integer factorization, discrete logarithm, and elliptic curve algebraic structures. There are a couple of aspects that need to be considered while employing such a cryptographic algorithm:

- 1. Generating a key pair must be computationally easy and inexpensive.
- 2. Encryption and decryption using these keys also must be easy and inexpensive.
- 3. It must be computationally infeasible to unlock a key while knowing the other key.
- 4. Encryption and decryption of a message need not be possible employing the identical key.

## 7.2 Applications of Asymmetric Key Algorithms

Asymmetric key algorithms can be used for encryption/decryption, digital signature, or both. They are described in the following sections in detail.

## 7.2.1 Encryption/Decryption

In the case of encrypting a message, the public key of the recipient is utilized to encrypt a message, which is not possible to decrypt by anyone who does not own the corresponding private key. In other words, the sending party uses the public key of the desired receiver to encrypt a message to be sent. That message can only be decrypted by the desired receiver, who holds the corresponding private key. Thus, it preserves the confidentiality of a message. An example of the encryption technique utilizing asymmetric key algorithms is illustrated in Figure 7.1. Let us assume that Alice and Bob are the two parties who previously decided to exchange their messages securely through non-secure communication media, like the Internet. They come to consent for using an asymmetric key algorithm. Therefore, both of them generate a pair of keys for each. One of them is kept secret and another

![](img/648975ece79a6ebc960543c56941acb9_152_0.png)

Figure 7.1 Encryption/decryption technique using asymmetric key algorithm.

one is exchanged between them. After receiving the public key of the other party, one stores it in his or her public-key ring. If Bob wants to send a secret message to Alice, he must encrypt the message utilizing Alice’s public key. On the other hand, after receiving this message from Bob, Alice employs her private key to decrypt. Similar procedures are also followed to exchange messages from Alice to Bob.

## 7.2.2 Digital Signature

In many cases, along with the confidentiality of a message, it is also necessary to verify the identity of the sender. This could be performed through a digital signature, which is an electronic signature generated through a mathematical scheme. There are three main reasons for applying a digital signature:

- 1. **Authentication:** Digital signatures are used to validate the source of a message. A receiver can make sure that the message has been sent from the valid user.
- 2. **Nonrepudiation:** A sender cannot deny the transmission of a message if it is digitally signed.
- 3. **Integrity:** It also preserves the integrity of a message by not allowing it to alter in transit.

Asymmetric key algorithms also can be utilized to sign a message digitally. A sender’s private key is utilized to sign a message, which can then be verified by the receiver who has access to the sender’s public key. If the message is decrypted successfully, it proves that the

![](img/648975ece79a6ebc960543c56941acb9_153_0.png)

Figure 7.2 Digital signature using asymmetric key algorithm.

sender had proper access to the private key, which is likely to be the authenticated person associated with the public key. It also verifies that the message has not been altered, as a change in the encrypted message would result in a change in the message digest. Recalling the previous example, if Bob wants to digitally sign the message, he must employ his private key to encrypt that message. After receiving that message, if Alice can decrypt the message using Bob’s public key, she can be assured that the message was transmitted by a legitimate party. This scenario is illustrated in Figure 7.2.

## 7.2.3 Encryption and Digital Signature

A message can be both encrypted and digitally signed at the same time by encrypting it twice with different keys and decrypting with their relevant keys. As mentioned in the previous sections, if two parties desire to exchange encrypted messages among themselves, the sender must encrypt a message with the public key of the receiver. Again, for digitally signing a message, the sender must encrypt the message with his or her private key. Therefore, whenever a sender wants both, he or she must encrypt a message with his or her private key (for digital signature), and then again encrypt that message using the receiver’s private key (for encryption). In this case, the sequence of encryptions needs to be maintained precisely to achieve the plaintext. On the other hand, after receiving this message, it must be decrypted using two relevant keys following the encryption sequence. If the plaintext is possible to acquire after the decryption, a receiver can

![](img/648975ece79a6ebc960543c56941acb9_154_0.png)

Figure 7.3 Encryption/decryption and digital signature using asymmetric key algorithm.

# Table 7.1 Application of Asymmetric Key Algorithms

| ENCRYPTION TECHNIQUE | ENCRYPTION/DECRYPTION | DIGITAL SIGNATURE | BOTH |
|---|---|---|---|
| Encrypting using receiver's public key | Yes | No | No |
| Encrypting using sender's private key | No | Yes | No |
| Encrypting using sender's private key and receiver's public key | Yes | Yes | Yes |

presume that the packet was received from a valid sender and the message is without any alteration. An example of such a technique is given in Figure 7.3.

A summary of the above discussions is given in Table 7.1.

In the next two chapters, renowned algorithms—RSA and elliptic curve cryptography—will be discussed in detail with their relative operational methods and implementation.

## Contents

- Keywords 135
- 8.1 The Concept 136
- 8.2 Operations 137
- 8.2.1 Key Generation 138
- 8.2.2 Encryption 140
- 8.2.3 Decryption 140
- 8.3 Applications of the RSA Algorithm 141
- 8.4 Implementation Code 141

## Keywords

- Asymmetric key algorithm
- Private key
- Public key
- Public-key decryption
- Public-key encryption
- RSA

In mid-1977, 1 year after the introduction of public-key cryptography by Diffie and Hellman, three young scientists of the Massachusetts Institute of Technology (MIT) took the concept of public-key cryptography and developed an algorithm that is known as the RSA algorithm. It is named after the surnames of the three inventors, Ron Rivest, Adi Shamir, and Leonard Adleman. In RSA, a pair of keys is generated where one key is revealed to the external world, known as a public key, and the other one is kept secret to the user, known as a private key. For generating keys, the RSA algorithm utilizes a number theory concept that is commonly known as the one-way function. A one-way function is easy to do in one way, but it is very difficult to reverse. Consequently, it is infeasible to derive the private key after knowing the public key of a user. Thus, the secrecy of a message remains intact.

## 8.1 The Concept

Unlike symmetric key cryptography, it is not mandatory to share any secret key among the parties involved in the secret message exchange. Then the question that may arise in our mind is: How does an asymmetric key ensure secrecy of a message? As mentioned previously, in asymmetric key cryptography, instead of generating a single key (which is usually the case for symmetric key cryptography), it generates a pair of keys. Among them, the public key is publicized and the private key is kept secret. These two keys are mathematically related. Since these keys are generated utilizing a one-way function, it is infeasible to generate a private key after knowing the public key, and vice versa. Again, a message encrypted through a key is not feasible to decrypt utilizing a similar key. Hence, the secrecy of a message is preserved.

Let us assume that Alice and Bob desire to exchange secret messages between themselves using asymmetric key cryptography, especially using the RSA algorithm. They first generate their relevant key sets and publicize the public key so that the other party can access it. The denotations of their public and private keys are PU_A and PR_A for Alice, and PU_B and PR_B for Bob. Each of the participants keeps his or her private key secret from the other. When Alice wants to send a message to Bob, she encrypts the message using PU_B, which she can access. For any message, M, Alice generates a ciphertext, C, as follows:

C = PU_B(M)

After receiving C, Bob can decrypt the message employing his private key, PR_B. This can be formally expressed as

M = PR_B(C)

Figure 8.1 portrays the steps that can be followed to exchange secret messages using the RSA algorithm. Any third party who intercepts C is not able to reproduce M even though it has access to PU_B because:

- In asymmetric key cryptography, it is infeasible to generate one key when you have access to the other key.
- A message that is encrypted through a key is not possible to decrypt utilizing a similar key.
