
**Nasrin Sultana**
Department of Computer Science
American International University–Bangladesh (AIUB)
Dhaka, Bangladesh

**Marat Zhanikeev**
Department of Artificial Intelligence
Computer Science and Systems Engineering
Kyushu Institute of Technology
Fukuoka, Japan

## BASICS OF SECURITY AND CRYPTOGRAPHY
AL-SAKIB KHAN PATHAN

## Contents

- Keywords 1
- 1.1 The Perimeter of Cryptography in Practice 7
- 1.2 Things That Cryptographic Technologies Cannot Do 9

### Keywords

- Asymmetric
- Cipher
- Cryptography
- Cryptology
- Key
- Plaintext
- Private
- Public
- Security
- Symmetric

To begin with, the purpose of this book is not to delve into the history of cryptography or to analyze the debate on the first occurrence of the technique in communications technologies. Instead, we aim to clarify various basic terminologies to give lucid understanding of the subject matter. Throughout the book, we will see various approaches to utilizing cryptographic techniques along with practical codes; however, the intent of this first chapter is to set the basics for the rest of the content.

The formal definition of *cryptography* could be noted in various ways; however, one is enough if that sums up all the associated meanings.

Cryptography is basically the science that employs mathematical logic to keep the information secure (a formal definition is mentioned later in this chapter for quick reference). It enables someone to securely store sensitive information or transmit information securely through insecure networks to keep it from being hacked, masqueraded, or altered. The history of cryptography starts from the ancient era when it was practiced by secret societies or by troops in battlefields. The necessity of such an approach increased with time. In the current information era, there is indeed no time at which information security is not necessary, and hence cryptography stands with strength among various essential technologies. From military to civilian or from government to individual, information security is tremendously necessary. Consequently, several algorithms are proposed, and they are implemented with various hardware. The basic idea of a cryptographic algorithm is to scramble information in such a way that illegitimate entities cannot unearth the concealed information. Cryptographic algorithms are also used to preserve the integrity of a message.

There are various terminologies/words or set of words that are often associated with the fields of cryptography. Here, let us learn the basic definitions of the major terminologies that may be frequently used in the relevant fields and within this book.

**Plaintext:** This is the information that a sender wants to transmit to a receiver. A synonym of this is *cleartext*.

**Encryption:** Encryption is the process of encoding messages (or information) in such a way that eavesdroppers or hackers cannot read it, but authorized parties can. In an encryption scheme, the message or information (i.e., plaintext) is encrypted using an encryption algorithm, turning it into an unreadable *ciphertext*.

**Ciphertext:** Ciphertext (sometimes spelled *cyphertext*) is the result of encryption performed on plaintext using an algorithm, called a cipher.

**Cipher:** A cipher (sometimes spelled *cypher*) is an algorithm for performing encryption or decryption—a series of well-defined steps that can be followed as a procedure. A relatively less common term is *encipherment*. A cipher is also called a *cryptological algorithm*.

**Decryption:** This is the process of decoding the encrypted text (i.e., ciphertext) and getting it back in the plaintext format.

**Cryptographic key:** Generally, a key or a set of keys is involved in encrypting a message. An identical key or a set of identical keys is used by the legitimate party to decrypt the message. A key is a piece of information (or a parameter) that determines the functional output of a cryptographic algorithm or cipher. Sometimes key means just some steps or rules to follow to twist the plaintext before transmitting it via a public medium (i.e., to generate ciphertext).

**Stream cipher:** A stream cipher is a method of encrypting text (to produce ciphertext) in which a cryptographic key and algorithm are applied to each binary digit in a data stream, one bit at a time. This method is not much used in modern cryptography. A typical operational flow diagram of stream cipher is shown in Figure 1.1.

**Block cipher:** A block cipher is a method of encrypting text (to produce ciphertext) in which a cryptographic key and algorithm are applied to a block of data (for example, 64 contiguous bits) at once as a group rather than one bit at a time. A sample diagram for a block cipher operation is shown in Figure 1.2. The feedback mechanism shown with a dotted line is optional but may be used to strengthen the process. A stronger mode is cipher feedback (CFB), which combines the plain block with the previous cipher block before encrypting it.

**Cryptology:** Cryptology is the general area of mathematics, such as number theory, and the application of formulas and algorithms, that underpin cryptography and cryptanalysis.

**Cryptography:** Cryptography and cryptology are often used as synonyms. However, a better understanding is that cryptology is the umbrella term under which comes cryptography

![](img/648975ece79a6ebc960543c56941acb9_24_0.png)

Figure 1.1 Operational diagram for a stream cipher.

![](img/648975ece79a6ebc960543c56941acb9_25_0.png)

and cryptanalysis. Cryptography is the science of information security. Cryptography includes techniques such as microdots, merging words with images, and other ways of hiding information in storage or transit. In today's computer-centric world, cryptography is most of the time associated with scrambling plaintext into ciphertext, and then back again (i.e., decryption). Individuals who practice this field are known as cryptographers.

**Cryptanalysis:** Cryptanalysis refers to the study of ciphers, ciphertext, or cryptosystems (that is, secret code systems) with the goal of finding weaknesses in these that would permit retrieval of the plaintext from the ciphertext, without necessarily knowing the key or the algorithm used for that. This is also known as breaking the cipher, ciphertext, or cryptosystem.

**Cryptosystem:** This is the shortened version of _cryptographic system_. A cryptosystem is a pair of algorithms that take a key and convert plaintext to ciphertext and back.

**Symmetric cryptography:** Symmetric cryptography (or symmetric key encryption) is a class of algorithms for cryptography that use the same cryptographic keys for both encryption of plaintext and decryption of ciphertext. Figure 1.3 shows the overview of the steps in symmetric cryptography. Symmetric key ciphers are valuable because

- It is relatively inexpensive to produce a strong key for these types of ciphers.
- The keys tend to be much smaller in size for the level of protection they afford.
- The algorithms are relatively inexpensive to process.

![](img/648975ece79a6ebc960543c56941acb9_26_0.png)

Figure 1.3 Operational model of symmetric cryptography.

![](img/648975ece79a6ebc960543c56941acb9_26_1.png)

Figure 1.4 Operational model of asymmetric key cryptography or public-key cryptography. The public key and the private key of user X are mathematically linked.

### Public-key cryptography or asymmetric cryptography:

Public-key cryptography (PKC), also known as asymmetric cryptography, refers to a cryptographic algorithm that requires two separate keys, one of which is secret (or private) and the other public. Although different, the two parts of this key pair are mathematically linked. Figure 1.4 shows a pictorial view of PKC operations.

Public-key cryptography enables the following:

1. Encryption and decryption, which allow two communicating parties to disguise data that they send to each other. The sender encrypts, or scrambles, the data before sending them via a communication medium (or such). The receiver decrypts, or unscrambles, the data after receiving them.
