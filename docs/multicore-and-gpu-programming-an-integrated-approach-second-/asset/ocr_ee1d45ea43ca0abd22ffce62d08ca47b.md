![](bbox=[0.16, 0.11, 0.78, 0.59])

enough to grant superiority to version 3. The different costs of the memory allocation and management calls (possibly affected by driver optimizations) are the ones that dictate the outcome.

The results demonstrate just how challenging CUDA program optimization can be: something that works for one situation does not work for another. This extends also to different devices, as new architectures can require a shift in the optimization approach. Proper testing of design alternatives is the recommended strategy.

# 6.15.2 Block cipher encryption

In this section we explore the use of CUDA and MPI for the encryption of large volumes of data on a cluster of GPU nodes, using the Advanced Encryption Standard (AES) algorithm.

AES was established in 2000 by the U.S. National Institute of Standards and Technology (NIST) as the successor to the Data Encryption Standard (DES) for the