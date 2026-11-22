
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

### 第 3 轮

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

### 第 4 轮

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

## 10.7 结论

消息摘要算法（如 MD5）主要用于实现数字签名，这需要上述所有一般属性。然而，属性要求可能因使用该算法的应用而异。应用程序可能依赖 MD5 的某些或所有属性。例如，某些应用程序使用 MD5 的单向属性。由于其伪随机性属性，MD5 也用作随机数生成机制的一部分。MD5 摘要在软件行业中被广泛使用，以确保传输的文件完好无损。例如，文件服务器通常为文件提供预计算的 MD5（称为 md5sum）校验和，以便用户可以匹配下载文件的校验和并验证完整性 [4]。大多数基于 Unix 的操作系统的发行版软件包中包含 MD5 求和实用程序。MD5 也可供 Windows 操作系统用户使用。他们可以安装 Microsoft 实用程序或使用第三方应用程序。这种类型的校验和也被 Android ROM（只读内存）使用。与其他摘要算法相比，MD5 简单且易于实现。它在 32 位机器上运行速度非常快。推断，找出两个具有相同消息摘要的消息的难度约为 2^64 次操作，而找出任何具有给定消息摘要的消息的难度约为 2^128 次操作。

## 参考文献

- 1. MD5. 命令行消息摘要实用程序, http://www.fourmilab.ch/md5/.
- 2. Li, J. MD5 消息摘要算法. 圣何塞州立大学计算机科学系.
- 3. MD5, 维基百科, http://en.wikipedia.org/wiki/MD5.
- 4. MD5 校验和, 维基百科, http://en.wikipedia.org/wiki/Md5sum.
- 5. MD5 消息摘要算法的可移植、快速且免费的实现 (RFC 1321), http://openwall.info/wiki/people/solar/software/public-domain-source-code/md5.
- 6. C++ MD5 函数, Zedwood, http://www.zedwood.com/article/cpp-md5-function.
- 7. CERT 漏洞通告 VU#836068. 2014 年 2 月 8 日从 Kb.cert.org 检索.
- 8. NIST.gov—计算机安全处—计算机安全资源中心. 从 csrc.nist.gov 检索.

## 目录

- 关键词 207
- 11.1 基本哈希函数概念 208
- 11.2 应用 208
- 11.3 SHA-1 步骤 209
- 11.3.1 追加原始消息长度和填充 209
- 11.3.2 初始化 210
- 11.3.3 消息处理 210
- 11.3.4 输出 212
- 11.4 示例 213
- 11.5 实现 216
- 11.6 结论 223

## 关键词

- 身份验证检查
- 哈希函数
- 完整性检查
- 安全哈希算法
- SHA-1

1990 年，Ron Rivest 发明了一种利用哈希函数概念的算法，称为消息摘要 4 (MD4)。他于 1992 年扩展了该算法，并将其命名为消息摘要 5 (MD5)。后来在 1993 年，美国国家标准与技术研究院 (NIST) 开发并发布了一种与 MD5 算法类似的算法，作为联邦信息处理标准 (FIPS 180)，称为安全哈希算法 (SHA)。它现在通常称为 SHA-0。在发现某些弱点之后
