

```c
struct PPN { // R6000 Physical Page Number
    unsigned int PFN : 22 ; // Page Frame Number
    int : 3 ; // unused
    unsigned int CCA : 3 ; // Cache Coherency Algorithm
    bool nonreachable : 1 ;
    bool dirty : 1 ;
    bool valid : 1 ;
    bool global : 1 ;
};
```

我们不得不查阅手册，才明白 PFN 和 CCA 应该被解释为无符号整数，但除此之外，我们可以直接根据图示写出结构体。位域从左到右填充一个字。你在冒号后给出一个整数值作为位数。你不能指定绝对位置（例如，第 8 位）。如果你用位域“消耗”的位数超过了一个字所能容纳的数量，放不下的字段会被放入下一个字。希望，这就是你想要的。一旦定义，位域的使用方式与其他变量完全相同：

```c
void part_of_VM_system(PPN * p )
{
    // ...
    if (p->dirty) { // contents changed
        // copy to disk
        p->dirty = 0 ;
    }
    // ...
}
```

位域主要让你免去为了获取字中间位置的信息而进行移位和掩码操作的麻烦。例如，给定一个名为 pn 的 PPN，我们可以这样提取 CCA：

```c
unsigned int x = pn.CCA; // extract CCA
```

如果我们用一个名为 pni 的 int 来表示相同的位，则可以改为写：

```c
unsigned int y = (pni>>4)&0x7; // extract CCA
```

也就是说，将 pni 右移，使 CCA 成为最左边的位，然后用 0x7（即最后三位置 1）屏蔽掉所有其他位。如果你查看机器代码，很可能会发现这两行生成的代码是相同的。

“缩写词汤”（CCA、PPN、PFN）在该层级的代码中很常见，脱离上下文几乎无法理解。

## 25.5.6 示例：简单加密

作为在数据以位和字节表示的层级上操作数据的示例，让我们考虑一个简单的加密算法：微型加密算法（TEA）。它最初由剑桥大学的 David Wheeler 编写（§22.2.1）。它很小巧，但防止未经授权的解密效果极佳。

不要过分钻研代码（除非你真的想这么做，并且愿意承担头痛的风险）。我们仅展示代码，以让你感受一些真实世界中有用的位操作代码的风味。如果你想深入研究加密，你需要一本单独的教材。有关该算法的更多信息及其他语言中的变体，请参见 http://en.wikipedia.org/wiki/Tiny_Encryption_Algorithm 和英国布拉德福德大学 Simon Shepherd 教授的 TEA 网站。这段代码并非旨在自解释（没有注释！）。

加密/解密（enciphering/deciphering）的基本思想很简单。我想给你发一些文本，但我不希望其他人读到它。因此，我以一种方式转换文本，使得那些不知道我具体如何修改它的人无法阅读——但你可以逆转我的转换并读取文本。这被称为加密。要加密，我使用一个算法（我们必须假设未经邀请的监听者知道）和一个称为“密钥”的字符串。你和我都持有密钥（并且希望未经邀请的监听者没有）。当你收到加密后的文本时，你使用“密钥”对其进行解密；也就是说，你重新构建我发送的“明文”。

TEA 接受一个由两个无符号长整数（v[0]、v[1]）组成的数组，表示要加密的八个字符；一个由两个无符号长整数（w[0]、w[1]）组成的数组，用于写入加密后的输出；以及一个由四个无符号长整数（k[0]...k[3]）组成的数组，即密钥：

```c
void encipher(
    const unsigned long *const v,
    unsigned long *const w,
    const unsigned long * const k)
{
    unsigned long y = v[0];
    unsigned long z = v[1];
    unsigned long sum = 0;
    unsigned long delta = 0x9E3779B9;
    unsigned long n = 32;
    while(n--> 0) {
        y += (z << 4 ^ z >> 5) + z ^ sum + k[sum&3];
        sum += delta;
        z += (y << 4 ^ y >> 5) + y ^ sum + k[sum>>11 & 3];
    }
    w[0]=y; w[1]=z;
}
```

请注意，所有数据都是无符号的，这样我们就可以对其执行位运算，而无需担心因对负数的特殊处理而带来的意外。移位（<< 和 >>）、异或（^）和按位与（&）完成了精确的工作，外加一个普通的（无符号）加法。这段代码专门针对 long 为 4 字节的机器编写。代码中充满了“魔术”常数（例如，它假设 sizeof(long) 为 4）。这通常不是个好主意，但这段特定的软件可以写在一张纸上。作为数学公式，它可以写在信封背面，或者——如最初所意图的那样——写在记忆力好的程序员脑子里。David Wheeler 想要在旅途中能够加密东西，而无需携带笔记本、笔记本电脑等。除了小巧之外，这段代码也很快。变量 n 决定迭代次数：迭代次数越高，加密越强。据我们所知，当 n==32 时，TEA 从未被破解。

以下是相应的解密函数：

```c
void decipher(
    const unsigned long *const v,
    unsigned long *const w,
    const unsigned long *const k)
{
    unsigned long y = v[0];
    unsigned long z = v[1];
    unsigned long sum = 0xC6EF3720;
    unsigned long delta = 0x9E3779B9;
    unsigned long n = 32;
    // sum = delta<<5, in general sum = delta * n
    while(n--> 0) {
        z -= (y << 4 ^ y >> 5) + y ^ sum + k[sum>>11 & 3];
        sum -= delta;
        y -= (z << 4 ^ z >> 5) + z ^ sum + k[sum&3];
    }
    w[0]=y; w[1]=z;
}
```

我们可以像下面这样使用 TEA 来生成一个要通过不安全连接发送的文件：

```c
int main() // sender
{
    const int nchar = 2*sizeof(long); // 64 bits
    const int kchar = 2*nchar; // 128 bits

    string op;
    string key;
    string infile;
    string outfile;
    cout << "please enter input file name, output file name, and key:\n";
    cin >> infile >> outfile >> key;
    while (key.size()<kchar) key += '0'; // pad key
    ifstream inf(infile.c_str());
    ofstream outf(outfile.c_str());
    if (!inf || !outf) error("bad file name");

    const unsigned long* k =
        reinterpret_cast<const unsigned long*>(key.data());

    unsigned long outptr[2];
    char inbuf[nchar];
    unsigned long* inptr = reinterpret_cast<unsigned long*>(inbuf);
    int count = 0;

    while (inf.get(inbuf[count])) {
        outf << hex; // use hexadecimal output
        if (++count == nchar) {
            encipher(inptr,outptr,k);
            // pad with leading zeros:
            outf << setw(8) << setfill('0') << outptr[0] << ' '
                 << setw(8) << setfill('0') << outptr[1] << ' ';
            count = 0;
        }
    }

    if (count) { // pad
        while(count != nchar) inbuf[count++] = '0';
        encipher(inptr,outptr,k);
        outf << outptr[0] << ' ' << outptr[1] << ' ';
    }
}
```

关键代码是 while 循环；其余部分只是辅助。while 循环将字符读入输入缓冲区 inbuf，每当它拥有 TEA 所需的八个字符时，就会将它们传递给 encipher()。TEA 不关心字符；事实上，它根本不知道自己在加密什么。例如，你可以加密一张照片或一通电话谈话。TEA 只关心它是否得到了 64 位（两个无符号长整数），以便它可以生成相应的 64 位。因此，我们获取 inbuf 的指针并将其强制转换为无符号长整数，然后将其传递给 TEA。我们对密钥也做同样的处理；TEA 将使用密钥的前 128 位（四个无符号长整数），因此我们对用户的输入进行“填充”，以确保有 128 位。最后一条语句用零填充文本，以凑齐 TEA 所需的 64 位（8 字节）的倍数。

我们如何传输加密后的文本？我们可以自由选择，但由于它只是“位”而不是 ASCII 或 Unicode 字符，我们无法真正将其视为普通文本。二进制 I/O（参见 §11.3.2）是一个选择，但在这里我们决定输出十六进制数字：

```
5b8fb57c 805fbcc2 db772335 2399941d 991206bc 0363a308
8f8111ac 38f3f2f3 9110a4bb c5e1389e 64d7efeb ba133559
4cc00f0a 067e7537 bde7925f f87045f0 472bad6e ddd228bc
a5686903 51cc9a61 fc19144e d3bcde62 fdb7dcb8 43d565e5
f1d3f026 b2887412 97580690 d2ea4ff8 2d8fb3b7 936cfa5d
6a13ef90 fd036721 b80035a1 7467fddb d32db67e 29923fde
197d4cd6 76874951 41e8ba43 e9644c2a eb10e848 ba67cdc8
7115211f dbe32069 e4e92f87 0bf3e33e 31b8942c c955b87a
44489114 18d4f2bc 256da1b5 c57b1788 9113c372 12662c23
eeb63c45 82499657 a8265f44 7c866aae 7c0a6631 e91475e1
5991ab8b 6aedbb73 71b642c4 8478f6f8 60b2fef4 d1eadde7
55f20835 1a6d34bf 202c3b86 66ae10ef 771993f3 11d1d0ab
74a8cdf4 4ce54f5a e5fda09d bcdbf110 259a1a19 b9643aa9
45f6da83 1e785919 07e8f5a2 101cf553 a34a79c4 217ca84d
30f666c6 b9ad8e72 ad30b83b 201cf553 a34a79c4 217ca84d
d018e61c d1c94ea6 6c473314 cd060ef1 6e16870e 45b94dc0
d7b4fcd4 96e0425a 7283397f 55b6427c 214340f9 8745882f
0602c1a2 b437c759 0ca03903 0b448460 eddd551e 313d4dd3
c3f943ed d2cae447 4d90bd61 f647c377 d09d303a ce1de974
f9449784 d4f60350 5d42b06c d4edbf54 17811b5f 4f723692
14d67edd 11da5447 67bc059a 4600e047 63e439e3 2e9d15f7
4f21bbbe 3d7c5e9b 433564e5 c3ff2597 3a1ea1df 305e2713
9421d209 2b52384e f78bfaee d03c1d58 6832680a 207609f3
912c5a59 ee31f147 2ebc3651 e017d9d6 d6d60ce2 2be1f2f9
eb9de5a8 95657e30 cad3f7da 7b0ce6f4 457daf44 0e257206
418c24a5 de687477 5c31b315 7744bffb 26800820 92224e9d
43c03a51 d168f2d1 624c54fe 73c99473 1bce8ffb 62452495
5de382c1 1a789445 aa00178a 3e583446 dcbd64c5 dda1e73
```

