

也就是说，将 pn 右移，使 CCA 成为最左侧的位，然后用 0x7 屏蔽掉所有其他位（即，最后三位被置位）。如果你查看机器代码，很可能会发现这两行生成的代码是相同的。

“缩写词汤”（CCA, PPN, PFN）在该层级的代码中很常见，脱离上下文几乎没有意义。

## 25.5.6 示例：简单加密

作为在数据以位和字节表示的层级上操作数据的示例，让我们考虑一个简单的加密算法：Tiny Encryption Algorithm（TEA）。它最初由剑桥大学的 David Wheeler 编写（§22.2.1）。它很小，但防止不需要的解密的保护非常出色。

不要过分钻研代码（除非你真的想并且愿意冒头痛的风险）。我们展示代码只是为了让你了解一些现实世界中有用的位操作代码的风味。如果你想研究加密，你需要一本单独的教材。有关更多信息和其他语言中的算法变体，请参见 http://en.wikipedia.org/wiki/Tiny_Encryption_Algorithm 和英国布拉德福德大学 Simon Shepherd 教授的 TEA 网站。代码不旨在自解释（没有注释！）。

加密/解密（也称为加密/解密）的基本思想很简单。我想给你发一些文本，但我不想让其他人读到它。因此，我以一种方式转换文本，使得那些不知道我确切修改方式的人无法阅读——但你可以逆转我的转换并读取文本。这被称为加密。要加密，我使用一个算法（我们必须假设未经邀请的监听者知道它）和一个称为“密钥”的字符串。你和我都有密钥（并且我们希望未经邀请的监听者没有）。当你收到加密文本时，你使用“密钥”对其进行解密，也就是说，你重构我发送的“明文”。

TEA 接受两个 unsigned long 组成的数组（v[0],v[1]）作为参数，表示要加密的八个字符，一个两个 unsigned long 组成的数组（w[0],w[1]），用于写入加密输出，以及一个四个 unsigned long 组成的数组（k[0]..k[3]），即密钥：

```
void encipher(
    const unsigned long *const v,
    unsigned long *const w,
    const unsigned long *const k)
{
    static_assert(sizeof(long)==4,"size of long wrong for TEA");

    unsigned long y = v[0];
    unsigned long z = v[1];
    unsigned long sum = 0;
    const unsigned long delta = 0x9E3779B9;

    for (unsigned long n = 32; n-->0; ) {
        y += (z<<5 ^ z>>5) + z ^ sum + k[sum&3];
        sum += delta;
        z += (y<<5 ^ y>>5) + y ^ sum + k[sum>>11 & 3];
    }

    w[0]=y;
    w[1]=z;
}
```

请注意，所有数据都是无符号的，因此我们可以对其执行位操作，而无需担心因负数特殊处理而引起的意外。移位（<< 和 >>）、异或（^）和按位与（&）完成基本工作，外加普通（无符号）加法作为补充。此代码专为 long 为 4 字节的机器编写。代码中充满了“魔法”常数（例如，它假设 sizeof(long) 为 4）。这通常不是个好主意，但这段特定的软件可以写在一张纸上。作为数学公式，它可以写在信封背面，或者——如最初所意图的——写在记忆力好的程序员脑子里。David Wheeler 想要在旅途中能够加密东西，而无需携带笔记本、笔记本电脑等。除了体积小之外，这段代码也很快。变量 n 决定迭代次数：迭代次数越高，加密越强。据我们所知，对于 n=32，TEA 从未被破解。

以下是相应的解密函数：

```
void decipher(
    const unsigned long *const v,
    unsigned long *const w,
    const unsigned long *const k)
{
    static_assert(sizeof(long)==4, "size of long wrong for TEA");

    unsigned long y = v[0];
    unsigned long z = v[1];
    unsigned long sum = 0xC6EF3720;
    const unsigned long delta = 0x9E3779B9;

    // sum = delta<<5, in general sum = delta * n
    for (unsigned long n = 32; n--> 0; ) {
        z -= (y << 4 ^ y >> 5) + y ^ sum + k[sum>>11 & 3];
        sum -= delta;
        y -= (z << 4 ^ z >> 5) + z ^ sum + k[sum&3];
    }
    w[0]=y;
    w[1]=z;
}
```

我们可以像这样使用 TEA 来生成一个要通过不安全连接发送的文件：

```
int main() // sender
{
    const int nchar = 2*sizeof(long); // 64 bits
    const int kchar = 2*nchar; // 128 bits

    string op;
    string key;
    string infile;
    string outfile;
    cout << "please enter inputfile name, output file name, and key: ";
    cin >> infile >> outfile >> key;
    while (key.size()<kchar) key += '0'; // pad key
    ifstream in(infile);
    ofstream out(outfile);
    if (!in || !out) error("bad file name");

    const unsigned long* k =
        reinterpret_cast<const unsigned long*>(key.data());

    unsigned long outptr[2];
    char inbuf[nchar];
    unsigned long* inptr = reinterpret_cast<unsigned long*>(inbuf);
    int count = 0;

    while (in.get(inbuf[count])) {
        out << hex; // use hexadecimal output
        if (++count == nchar) {
            encipher(inptr, outptr, k);
            // pad with leading zeros:
            out << setw(8) << setfill('0') << outptr[0] << '<'
                << setw(8) << setfill('0') << outptr[1] << '<';
            count = 0;
        }
    }
    if (count) { // pad
        while(count != nchar) inbuf[count++] = '0';
        encipher(inptr,outptr,k);
        out << outptr[0] << '<' << outptr[1] << '<';
    }
}
```

关键代码是 while 循环；其余部分只是辅助。while 循环将字符读入输入缓冲区 inbuf，每当它拥有 TEA 所需的八个字符时，就会将它们传递给 encipher()。TEA 不关心字符；事实上，它根本不知道自己在加密什么。例如，你可以加密一张照片或一通电话谈话。TEA 关心的只是给它 64 位（两个 unsigned long），以便它可以生成相应的 64 位。因此，我们获取 inbuf 的指针并将其强制转换为 unsigned long*，然后将其传递给 TEA。我们对密钥也做同样的处理；TEA 将使用密钥的前 128 位（四个 unsigned long），因此我们对用户输入进行“填充”以确保有 128 位。最后一条语句用零填充文本，以凑齐 TEA 所需的 64 位（8 字节）的倍数。

我们如何传输加密文本？我们可以自由选择，但由于它只是“位”而不是 ASCII 或 Unicode 字符，我们无法真正将其视为普通文本。二进制 I/O（参见 §11.3.2）是一个选择，但在这里我们决定将输出字作为十六进制数输出：

| 5b8fb57c | 806fbcee | 2db72335 | 23989d1d | 991206bc | 0363a308 |
| 8f8111ac | 383f22f3 | 9110a4bb | c5e13d9f | 64d70fe8 | ba133559 |
| 4cc0040a | 6f77e537 | bdb7925e | f87045e0 | 472bad6e | dd228bc3 |
| a5686903 | 51cc9a61 | fc19144e | d3bcd6e2 | 4fd7dc85 | 43d56ae5 |
| f1d3f026 | b2887412 | 97580690 | d2ea4f8b | 2d8fb3b7 | 936cfa6d |
| 6a13ef90 | fd036721 | b80035e1 | 7467d8d8 | d32bb67e | 29923dfe |
| 197dcd46 | 76874951 | 41e8a443 | e96442ea | b1e0b848 | ba67dcdd |
| 7115211f | dbe3206e | 4e9228f7 | 8bf3633e | b189f42c | c965897a |
| 44489114 | 18d4f2bc | 256dab1f | c57b1798 | 9113c372 | 12662c23 |
| eeb63c45 | 82499657 | a8265444 | 7c66aa6e | 7c80a631 | e91475e1 |
| 5991ab8b | 6aeddb73 | 71b642c4 | 8d78f68b | d602bfc4 | d1eaddc7 |
| 55f20835 | 1a6d3a4b | 202c36b8 | 66a1e0f2 | 771993f3 | 1d1d0ab |
| 74a8cfd4 | 4ce54f5a | e5fda09d | acbdf110 | 259a1a19 | b964a3a9 |
| 456dfda3 | 1e78591b | 07c8f5e2 | 101641ec | dc0d97e1 | 60deb11 |
| b9ad8e72 | ad30b839 | 201cf553 | a34a79c4 | 217ca84d | 30f666c6 |
| d018e61c | d1c94ae6 | 6ca73314 | cd60de71 | 6e16870e | 4b594dc0 |
| d7b44fcd | 96c0425a | 7283971e | d5b6427c | 214340e9 | 8745882f |
| 0602c1a2 | b437c759 | ac0e3903 | bbd48460 | ed0551e | 31d34dd3 |
| c3f943ad | d2cae477 | d49d0b61 | f647c377 | d9d303a | ced1e974 |
| f944978d | df460350 | 5d42b06c | d4dedb54 | 17811b5f | 4f723692 |
| 14d67edb | 11d454f7 | 67bc059a | 4600047 | 63e439e3 | 2e9d15f7 |
| 4f21bbbe | 3d7c5e9b | 433564f5 | c3f22597 | 31ae1adf | 3052d713 |
| 9421d209 | 2b52384e | 2f78bae7 | d031cf58 | 6832680a | 207609e3 |
| 9f2c5a59 | ee31f147 | 2ebc3651 | e017c946 | d6460ce2 | 2be1f2e9 |
| eb9de5a8 | 95657e30 | cad377da | 7bec06e4 | 457dae44 | eb257206 |
| 418c24a5 | de687477 | 5c1b3155 | f744fbff | 26800820 | 92224e9d |
| 43c03a51 | d168f2d1 | 62c454fe | 73c99473 | 1bc8efbb | 62452495 |
| 5de382c1 | 1a789445 | aa00178a | 3e583446 | dcb6dc45 | ddda1e73 |
| fa16d8a2 | 60bc109e | 7102ce40 | 9fed3a0b | 44245e5d | f612ed4c |
| b5c161f8 | 97ff2c0c | 1db05674 | 45965600 | b04c0afa | b537a770 |
| 9ab9bee7 | 1624516c | 0d3e55b8 | 6de6dae7 | d159b10e | 71d5c1a6 |
| bbb8b7de | 316a0fc9 | 62e01ad3 | 0a24451f | 86365842 | 52dabf4d |
| 372ae18b | 945cf281 | 35c9e847 | 07e8f794 | 3e66d9a5 | a08a934 |
| 239afb5a | 5f3fafc6 | 659d805 | fafc4378 | 4c2048d6 | e8f4e939 |
| 31167493 | 43d17818 | 99ba2444 | 55d8aeee | 7990e7e7 | 43d26aef |
| d5682864 | 05e641dc | b5948e8c | 03457e3e | 80c934fe | cc5ad4f9 |
| 0dc16bb2 | a590a1ef | d62ef1cd | f8fbfb67 | 30c17f12 | 718d4d9a |
| 43295fed | 561de2a0 | | | | |

## 尝试一下

> 密钥是 bs；文本是什么？

任何安全专家都会告诉你，将明文和加密文件一起存储是个愚蠢的主意，并且关于填充、使用两个字母的密钥等也会发表意见，但这是一本编程书，而不是计算机安全方面的书。

我们通过读取加密文本并找回原始内容来测试程序。编写程序时，能够进行简单的正确性测试总是件好事。

