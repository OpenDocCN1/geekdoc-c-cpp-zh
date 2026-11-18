# Table 2. Comparison to execution time of schemes for encryption and decryption, while n = 512 bits

| Schemes | Plaintext Encoding | Encryption | Decryption |
|---|---|---|---|
| Three Knapsacks without plaintext encoding | - | 0.068 ms | 34.936 ms |
| Three Knapsacks with plaintext encoding | 0.382 ms | 0.055 ms | 7.499 ms |

The encryption and decryption time in the proposed scheme is 7.499 ms when n = 512 bits. Three Knapsacks without using plaintext encoding took 34.936 ms to do the encryption and decryption. The simulating results show that the proposed scheme is about 4 times faster than the scheme of three knapsacks without plaintext encoding. The computation analysis supports such simulation result. Under the same simulating condition, the RSA algorithm spends 1.180ms for encryption and decryption when n = 512 bits. For relative secure level, the RSA algorithm consumes 8.770 ms for the same operations when n = 1024 bits. The proposed scheme is efficient to encryption and decryption.

The security analysis shows that the proposed scheme with n = 256, u = 128 and t = 10 is secure against all existing attacks at present. Table 3 shows the comparison to schemes in the same security levels with n = 256 and n = 512.

# Table 3. Comparison to schemes for encryption and decryption

| Schemes | Encoded message size n | Message size u | Execution time |
|---|---|---|---|
| Three Knapsacks with plaintext encoding | 256 bits | 128 bits | 1.565 ms |
| | 512 bits | 256 bits | 7.936 ms |
| Three Knapsacks without plaintext encoding | 256 bits | 256 bits | 6.246 ms |
| | 512 bits | 512 bits | 35.004 ms |

We simulate and compare the execution time from n = 64 to n = 512 for schemes. Fig. 2 shows the executing time of encryption and decryption. The proposed scheme is much faster than three knapsacks without plaintext encoding under the same knapsacks dimension n.

# 6 Conclusion

In this paper, we propose a new cryptosystem based on three knapsacks with plaintext encoding. The proposed scheme with LLL algorithm can be secure against the low