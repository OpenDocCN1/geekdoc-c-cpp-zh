
```
GG (c, d, a, b, x[11], 14, 0x265e5a51);/* 19 */
GG (b, c, d, a, x[0], 20, 0xe9b6c7aa);/* 20 */
GG (a, b, c, d, x[5], 5, 0xd62f105d);/* 21 */
GG (d, a, b, c, x[10], 9, 0x2441453);/* 22 */
GG (c, d, a, b, x[15], 14, 0xd8a1e681);/* 23 */
GG (b, c, d, a, x[4], 20, 0xe7d3fbc8);/* 24 */
GG (a, b, c, d, x[9], 5, 0x21e1cde6);/* 25 */
GG (d, a, b, c, x[14], 9, 0xc33707d6);/* 26 */
GG (c, d, a, b, x[3], 14, 0xf4d50d87);/* 27 */
GG (b, c, d, a, x[8], 20, 0x455a14ed);/* 28 */
GG (a, b, c, d, x[13], 5, 0xa9e3e905);/* 29 */
GG (d, a, b, c, x[2], 9, 0xfcefa3f8);/* 30 */
GG (c, d, a, b, x[7], 14, 0x676f02d9);/* 31 */
GG (b, c, d, a, x[12], 20, 0x8d2a4c8a);/* 32 */
```

### Round 3

```
HH (a, b, c, d, x[5], 4, 0xfffa3942);/* 33 */
HH (d, a, b, c, x[8], 11, 0x8771f681);/* 34 */
HH (c, d, a, b, x[11], 16, 0x6d9d6122);/* 35 */
HH (b, c, d, a, x[14], 23, 0xfde5380c);/* 36 */
HH (a, b, c, d, x[1], 4, 0xa4beea44);/* 37 */
HH (d, a, b, c, x[4], 11, 0x4bdecfa9);/* 38 */
HH (c, d, a, b, x[7], 16, 0xf6bb4b60);/* 39 */
HH (b, c, d, a, x[10], 23, 0xbebfbc70);/* 40 */
HH (a, b, c, d, x[13], 4, 0x289b7ec6);/* 41 */
HH (d, a, b, c, x[0], 11, 0xeaa127fa);/* 42 */
HH (c, d, a, b, x[3], 16, 0xd4ef3085);/* 43 */
HH (b, c, d, a, x[6], 23, 0x4881d05);/* 44 */
HH (a, b, c, d, x[9], 4, 0xd9d4d039);/* 45 */
HH (d, a, b, c, x[12], 11, 0xe6db99e5);/* 46 */
HH (c, d, a, b, x[15], 16, 0x1fa27cf8);/* 47 */
HH (b, c, d, a, x[2], 23, 0xc4ac5665);/* 48 */
```

### Round 4

```
II (a, b, c, d, x[0], 6, 0xf4292244);/* 49 */
II (d, a, b, c, x[7], 10, 0x432aff97);/* 50 */
II (c, d, a, b, x[14], 15, 0xab9423a7);/* 51 */
II (b, c, d, a, x[5], 21, 0xfc93a039);/* 52 */
II (a, b, c, d, x[12], 6, 0x655b59c3);/* 53 */
II (d, a, b, c, x[3], 10, 0x8f0ccc92);/* 54 */
II (c, d, a, b, x[10], 15, 0xffeff47d);/* 55 */
II (b, c, d, a, x[1], 21, 0x85845dd1);/* 56 */
II (a, b, c, d, x[8], 6, 0x6fa87e4f);/* 57 */
II (d, a, b, c, x[15], 10, 0xfe2ce6e0);/* 58 */
II (c, d, a, b, x[6], 15, 0xa3014314);/* 59 */
II (b, c, d, a, x[13], 21, 0x4e0811a1);/* 60 */
II (a, b, c, d, x[4], 6, 0xf7537e82);/* 61 */
II (d, a, b, c, x[11], 10, 0xbd3af235);/* 62 */
II (c, d, a, b, x[2], 15, 0x2ad7d2bb);/* 63 */
II (b, c, d, a, x[9], 21, 0xeb86d391);/* 64 */
```

```
state[0] += a;
state[1] += b;
state[2] += c;
state[3] += d;
```

```
//Zeroize sensitive information.
memset(x, 0, sizeof x);
}
```

```
void MD5::update(const unsigned char input[],
                 size_type length)
{
    //compute number of bytes mod 64
    size_type index = count[0] / 8 % blocksize;
    //Update number of bits
    if ((count[0] += (length << 3)) < (length << 3))
        count[1]++;
    count[1] += (length >> 29);
    //number of bytes we need to fill in buffer
    size_type firstpart = 64 - index;
    size_type i;
    //transform as many times as possible.
    if (length >= firstpart)
    {
        //fill buffer first, transform
        memcpy(&buffer[index], input, firstpart);
        transform(buffer);
        //transform chunks of blocksize (64 bytes)
        for (i = firstpart; i + blocksize <= length;
             i += blocksize)
            transform(&input[i]);
        index = 0;
    }
    else
        i = 0;
    //buffer remaining input
    memcpy(&buffer[index], &input[i], length - i);
}
```

```
//for convenience provide a version with signed char
void MD5::update(const char input[], size_type length)
{
    update((const unsigned char *)input, length);
}
```

```
//MD5 finalization. Ends an MD5 message-digest
//operation, writing the message digest and zeroizing the context.
MD5& MD5::finalize()
{
    static unsigned char padding[64] = {
        0x80, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
        0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
        0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
        0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0
    };

    if (!finalized) {
        //Save number of bits
        unsigned char bits[8];
        encode(bits, count, 8);
    }

    //pad out to 56 mod 64.
    size_type padLen = (index < 56) ? (56 - index) : (120 - index);
    update(padding, padLen);

    //Append length (before padding)
    update(bits, 8);

    //Store state in digest
    encode(digest, state, 16);
    //Zeroize sensitive information.
    memset(buffer, 0, sizeof buffer);
    memset(count, 0, sizeof count);

    finalized = true;
}

return *this;
}
```

```
//return hex representation of digest as string
```

```
string MD5::hexdigest() const
{
    if (!initialized)
        return "";

    char buf[33];
    for (int i = 0; i < 16; i++)
        sprintf(buf + i * 2, "%02X", digest[i]);
    buf[32] = 0;

    return string(buf);
}
```

```
ostream &operator<<(ostream &out, MD5 md5)
{
    return out << md5.hexdigest();
}
```

```
string md5(const string str)
{
    MD5 md5 = MD5(str);
    return md5.hexdigest();
}
```

```
int main(int argc, char *argv[])
{
    cout << "md5 of 'grape': " << md5("grape") << endl;
    return 0;
}
```

## 10.7 Conclusion

Message digest algorithms such as MD5 are mainly used in implementing a digital signature, which requires all of the general properties mentioned above. However, the property requirement may vary based on which application is using this algorithm. An application may depend on some or all of the properties of the MD5. For example, some applications use the one-way property of an MD5. Because of its property of pseudorandomness, MD5 is also used to be part of the mechanism for random number generation. MD5 digests have been widely used in the software industry to provide some assurance that a transferred file has arrived unbroken. For example, file servers often provide a precomputed MD5 (known as md5sum) checksums for the files so that a user can match the checksum of the downloaded file and verify the integrity [4]. Most Unix-based operating systems’ distribution package includes MD5 sum utilities. MD5 is also available to Windows operating system users. They may install a Microsoft utility or use third-party applications. This type of checksum is also utilized by Android ROMs (read-only memories). Compared to other digest algorithms, MD5 is simple and easy to implement. It performs very fast on a 32-bit machine. It is inferred that the difficulty of coming up with two messages having the identical message digest is on the order of 2^64 operations, and the difficulty of coming up with any message having a given message digest is on the order of 2^128 operations.

## References

- 1. MD5. Command Line Message Digest Utility, http://www.fourmilab.ch/md5/.
- 2. Li, J. MD5 Message Digest Algorithm. Computer Science Department, San Jose State University.
- 3. MD5, Wikipedia, http://en.wikipedia.org/wiki/MD5.
- 4. MD5 Sum, Wikipedia, http://en.wikipedia.org/wiki/Md5sum.
- 5. A Portable, Fast, and Free Implementation of the MD5 Message-Digest Algorithm (RFC 1321), http://openwall.info/wiki/people/solar/software/public-domain-source-code/md5.
- 6. C++ MD5 Function, Zedwood, http://www.zedwood.com/article/cpp-md5-function.
- 7. CERT Vulnerability Note VU#836068. Retrieved February 8, 2014, from Kb.cert.org.
- 8. NIST.gov—Computer Security Division—Computer Security Resource Center. Retrieved from csrc.nist.gov.

## Contents

- Keywords 207
- 11.1 Basic Hash Function Concept 208
- 11.2 Applications 208
- 11.3 Steps of SHA-1 209
- 11.3.1 Appending Original Message Lengths and Padding 209
- 11.3.2 Initialization 210
- 11.3.3 Message Processing 210
- 11.3.4 Output 212
- 11.4 An Example 213
- 11.5 Implementation 216
- 11.6 Conclusion 223

## Keywords

- Authentication check
- Hash function
- Integrity check
- Secure Hash Algorithm
- SHA-1

In 1990, Ron Rivest invented an algorithm utilizing the concept of hash function, called Message Digest 4 (MD4). He extended that algorithm in 1992, and named it Message Digest 5 (MD5). Later in 1993, the National Institute of Standards and Technology (NIST) developed and published an algorithm as a Federal Information Processing Standard (FIPS 180) that is analogous to the MD5 algorithm, called Secure Hash Algorithm (SHA). It is now often named SHA-0. After discovering some weaknesses in
