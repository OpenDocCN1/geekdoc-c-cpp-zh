# 3.18 CHECKING INTEGRITY OF DATA

Ensuring data integrity is crucial in many applications, as it ensures that data remains unchanged and uncorrupted during storage, transmission, or processing. In this chapter, we will explore different techniques for checking data integrity using hash functions. We will discuss CRC (Cyclic Redundancy Check), cryptographic hash functions, and digital signatures. These techniques offer varying levels of security and are used in different scenarios based on the requirements of the system.

# CRC (Cyclic Redundancy Check)

CRC is a widely used technique for detecting errors or changes in data during transmission or storage. It employs a mathematical algorithm to generate a fixed-size checksum or hash value based on the input data. The generated CRC is compared with the CRC calculated at the receiving end to verify data integrity. CRC is efficient and commonly used in applications where error detection is the primary concern, such as network communication and data storage. However, it does not provide strong security against intentional tampering.

# Cryptographic Hash Functions

Cryptographic hash functions are specifically designed to provide data integrity and security. They generate fixed-size hash values or digests based on the input data, ensuring that any slight change in the input produces a significantly different output. Cryptographic hash functions, such as MD5, SHA-1, SHA-256, and SHA-3, are commonly used in applications like digital signatures, password storage, and data verification. They are computationally secure and resistant to tampering, making them suitable for protecting against accidental or intentional data modification.