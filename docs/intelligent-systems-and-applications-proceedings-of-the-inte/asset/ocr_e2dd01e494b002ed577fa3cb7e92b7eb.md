The rest of this paper is organized as follows. We give the formal definition of FF-PECKS in Section 2. Review of Zhang and Zhang’s scheme is shown in Section 3. The proposed scheme, attaching efficiency comparison and security analysis, is introduced in details in Section 4 and 5. Finally, the conclusions are given in Section 6, together with the future works.

# ## 2 Model

# ### 2.1 Framework of PECKS

Let W be a keyword. Suppose a user Alice wants to store some encrypted data with keywords W1, W2, ..., Wm. She stores the following message:
[E_Apub(M)||PECKS(Apub, W1, ..., Wm)] = [E_Apub(M)||Cp],

where Apub is his public key. M is the plaintext, E is a secure symmetric encryption, m is the number of keywords, and PECKS is the keyword searchable encryption. For traditional FB-PECKS schemes, they have to follow the assumption which is reasonable for encrypted relational database [7, 14, 15].

**Assumption 1.** In FB-PECKS, one keyword does not appear in two different fields. Each message has to follow the keyword field. For example, if the message is like email, we can define four fields: {From}, {To}, {Date}, and {Subject}. The email contains keywords, {From: Bob}, {To: Alice}, {Date: 2014/02/14}, and {Subject: Love}. The keyword “Bob” is in the field “From” < NULL > is put as an empty field, where < NULL > cannot be used to generate the trapdoor. We take a set Dt = {Wt,1, ..., Wt,m} which denotes the m keywords of the field in the i^th document. W is a set of all keywords such that Wt,i ∈ W and Dt ⊂ W. < NULL > ∉ W can be a word or random value.

# ### 2.2 Definition of PECKS

The format of a message for a field-free key encryption scheme is similar to FB-PECKS except no field. PECKS consists of the following polynomial time randomized algorithms:

+   1. **KeyGen**(1^k). The receiver Alice gives a security parameter 1^k, and then produces a key pair (Apub, Apri).
+   2. **PEKS**(Apub, D). A sender Bob uses Alice’s public key Apub and a set D = {W1, ..., Wi} where D ⊂ W, then he gets a ciphertext CD. He sends the encrypted message, EApub(M)||CD, to the server.
+   3. **Trapdoor**(Apri, Q). The receiver Alice uses her private key Apri and a queried set Q = {W1, ..., Wq} where Q ⊂ W, then she generates a trapdoor TQ and sends TQ to the server.
+   4. **Test**(CD, TQ). The server takes the ciphertext CD and a trapdoor TQ as inputs. Finally, it output 1 if Q ⊆ D, then returns EApub(M) to Alice; Otherwise, outputs 0.