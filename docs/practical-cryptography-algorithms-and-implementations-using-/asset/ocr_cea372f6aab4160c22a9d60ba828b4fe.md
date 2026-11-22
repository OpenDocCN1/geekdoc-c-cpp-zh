message encryption and decryption, there is a need for string handling. During the process of encryption and decryption, the functionalities are like string length calculation, string copy from one place to another, and the input-output of a string message or ciphertext.

**iostream**: The basic header file of the C++ library. It is the header that consists of the core library of C++. The core library is mostly focused on the input-output stream-related functions. I and O refer to input and output, respectively. On the other hand, stream refers to the flow of bits in the input and output buffers of the computer system.

**cstdlib**: Defines multiple general purpose functions, such as the functions related to random number generation, communication with the system, and arithmetic operations.

# 5.5.2 The DES Class

```
class DES{
public:
    int keyi[16] [48] ,
    total[64] ,
    left[32] ,
    right[32] ,
    ck[28] ,
    dk[28] ,
    expansion[48] ,
    z[48] ,
    xor1[48] ,
    sub[32] ,
    p[32] ,
    xor2[32] ,
    temp[64] ,
    pc1[56] ,
    ip[64] ,
    inv[8] [8] ;

    char final[1000] ;
    void keygen() ;
    void PermChoice1() ;
    void split_key() ;
    //left circular shifts take place
    void PermChoice2() ;
```