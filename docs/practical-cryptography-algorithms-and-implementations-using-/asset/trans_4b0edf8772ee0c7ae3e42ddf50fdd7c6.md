

## 5.5.4 DES 类成员函数介绍

成员函数 IP() 负责对待加密的消息文本执行初始置换操作。

## 5.5.5 Keygen() 函数

```
1. void DES::keygen() {
2. PermChoice1();
3. splitKey();
4. int noshift = 0,round;
5. for(round = 1; round< 16; round++){
6. if(round == 1||round == 2||round ==
9||round == 16)
noshift = 1;
7.
8. else
9. noshift = 2;
10.
11. while(noshift>0) {
12. int t;
13. t = ck[0];
14. for(int i = 0; i<28; i++)
15. ck[i] = ck[i+1];
16. ck[27] = t;
17. t = dk[0];
18. for(int i = 0; i<28; i++)
19. dk[i] = dk[i+1];
20. dk[27] = t;
21. noshift--;
22. }
23. cout << endl << "round " << round
<< endl;
24. PermChoice2();
25. for(int i = 0; i<48; i++) //stores
each of the subkeys
26. key1[round-1][i] = z[i];
27.
28. }
```

密钥用于生成 16 个不同的子密钥。要生成这些子密钥，需要执行各种操作，使子密钥呈现出适当的变化，从而帮助这些密钥尽可能强大。函数 keygen() 的基本功能包括：选择一个密钥，对该密钥执行置换选项 1，将该单个密钥分成两部分，进行左循环移位以生成 16 个子密钥，最后，通过对它们应用置换选项 2 生成 16 个密钥。

PermChoice1() 将实际的 64 位密钥转换为 56 位密钥。PermChoice1() 函数的详细信息在本章的下一节中描述。另一个名为 split_key() 的函数将 56 位置换后的密钥分成两部分，使每部分长度为 28 位。在上述代码的第四行中，声明了用于跟踪移位次数和轮数的变量。由于子密钥有 16 个，因此有 16 轮处理步骤。

第六行显示左循环移位的次数，该次数随轮数而变化。并非所有轮次都有相同数量的左循环移位。从第 11 行到第 22 行执行左循环移位操作。移位操作应用于名为 ck 和 dk 的数组，因为分割后的子密钥存储在这些数组中。第 23 行输出当前轮数。for 循环的范围是从第 5 行到第 27 行；该范围内的代码对 16 轮中的每一轮都重复执行。移位后的位分别在第 15 行和第 19 行存储到 ck 和 dk 数组中。然后在第 24 行，置换选项 2 发挥作用，实际上对每个 56 位子密钥进行置换，将它们全部转换为 48 位子密钥。执行 PermChoice2() 函数后，名为 z[] 的数组保存 48 位子密钥的置换位，在第 26 行，48 位子密钥存储在 key1[][] 数组中。因此，每个 48 位的 16 个子密钥都被创建并存储在 key1[][] 数组中。

## 5.5.6 PermChoice1() 函数

```
1. void DES::PermChoice1() {//Permutation Choice-1
2. cout << "key: " << endl;
3. for (int i = 0; i < 64; i++) {
4. cout << key1[i] << "\t";
5. if (((i + 1) % 8) == 0) cout << endl;
6. }
7. int k = 57,1;
8. for(i = 0; i<28; i++) {
9. pc1[i] = key[k-1];
10. if(k-8>0) k = k-8;
11. else k = k+57;
12. }
13. k = 63;
14.     for(i = 28; i<52; i++){
15.         pc1[i] = key[k-1];
16.         if(k-8==0) k = k-8;
17.         else k = k+55;
18.     }
19.     k = 28;
20.     for(i = 52; i<56; i++){
21.         pc1[i] = key[k-1];
22.         k = k-8;
23.     }
24.     cout << endl << "After permutation choice 1:"
<< endl;
25.     for (i = 0; i < 56; i++){
26.         cout << pc1[i] << "\t";
27.         if(((i + 1) % 7) == 0) cout << endl;
28.     }
29. }
```

在上述函数定义中，首先调用 PermChoice1() 函数对单个密钥执行第一次置换操作。对 64 位密钥执行第一次置换操作后，结果密钥保留 56 位。其余位从实际密钥中删除。上述函数的最终产品是 56 位密钥。源代码中的所有 cout 关键字都是为了提供适当的输出，以便用户可以清楚了解程序的运行情况以及所有语句是否给出了正确的输出。

对于 64 位密钥中的每个块，每个八位组的最后一位都会被移除。64 位密钥中有八个块。如果每个块都丢失 1 位，总位数将变为 56 位。因此，生成 56 位密钥并存储在名为 pc1[] 的数组中。

## 5.5.7 Split_Key() 函数

```
1.     void DES::split_key(){
2.         int i,k = 0;
3.         for(i = 0; i<28; i++){ //creates 56
4.             bits key with Permutation by PC-1
5.             ck[i] = pc1[i];
6.         }
7.         for(i = 28; i<56; i++){
8.             dk[k] = pc1[i];
9.             k++;
10.         }
11.         cout << endl << "Print C0 " << endl;
12.         for(i = 0; i<28; i++){ //Left 28
13.             bits of permuted 56 bit key
14.             cout << ck[i] << "\t";
15.             if (((i + 1)% 7) == 0) cout
16.                 << endl;
17.         }
18.         cout << endl << "Print D0 " << endl;
19.         for(i = 28; i<56; i++){ //right 28
20.             bits of permuted 56 bit key
21.             cout << dk[i] << "\t";
22.             if (((i + 1)% 7) == 0) cout
23.                 << endl;
24.         }
25.     }
```

执行 _split_key()_ 函数后，存储在 _pc1[64]_ 中的 56 位密钥被分成两部分。一部分存储在 _ck[28]_ 中，另一部分存储在 _dk[28]_ 中。这两个数组都可以容纳 28 位值，因此执行第 3 到第 9 行，将 56 位密钥分成两部分并存储在 _ck[28]_ 和 _dk[28]_ 数组中。其余行（第 10 到第 19 行）是为了测试目的输出拆分后的密钥，以查看拆分是否完全正确。

## 5.5.8 PermChoice2() 函数

```
1.
    void DES::PermChoice2() {
2.
    int per[56],i,k,
3.
    for(i = 0; i<28; i++) per[i] =
4.
    ck[i];
5.
    for(k = 0,i = 28; i<56; i++) per[i]
6.
    = dk[k++];
7.
    z[0] = per[13];
8.
    z[1] = per[16];
9.
    z[2] = per[10];
10.
    z[3] = per[23];
11.
    z[4] = per[0];
12.
    z[5] = per[4];
13.
    z[6] = per[2];
14.
    z[7] = per[27];
15.
    z[8] = per[14];
16.
    z[9] = per[5];
17.
    z[10] = per[20];
18.
    z[11] = per[9];
19.
    z[12] = per[22];
20.
    z[13] = per[18];
21.
    z[14] = per[11];
22.
    z[15] = per[3];
23.
    z[16] = per[25];
24.
    z[17] = per[7];
25.
    z[18] = per[15];
26.
    z[19] = per[6];
27.
    z[20] = per[26];
28.
    z[21] = per[19];
29.
    z[22] = per[12];
30.
    z[23] = per[1];
31.
    z[24] = per[40];
32.
    z[25] = per[51];
33.
    z[26] = per[30];
34.
    z[27] = per[36];
35.
    z[28] = per[46];
36.
    z[29] = per[54];
37.
    z[30] = per[29];
38.
    z[31] = per[39];
39.
    z[32] = per[50];
40.
    z[33] = per[46];
41.
    z[34] = per[32];
42.
    z[35] = per[47];
43.
    z[36] = per[43];
44.
    z[37] = per[48];
45.
    z[38] = per[38];
46.
    z[39] = per[55];
47.
    z[40] = per[33];
48.
    z[41] = per[52];
49.
    z[42] = per[45];
50.
    z[43] = per[41];
51.
    z[44] = per[49];
52.
    z[45] = per[35];
53.
    z[46] = per[28];
54.
    z[47] = per[31];
55.
    cout << endl << "After permutation
    choice 2 " << endl;
56.
    for(int i = 0; i<48; i++){
    //creates the 48 bits permutation
    table(PC-2)
57.
    cout << z[i] << "\t";
58.
        if (((i + 1) % 6) == 0) cout
                    << endl;
59.
        } //for ends here
60.
        } //PermChoice2 function ends here
```

上述函数 PermChoice2() 为每一轮分别调用一次。因此，该函数被调用 16 次。该函数的基本目标是将当前轮的 56 位密钥缩减为 48 位密钥。将密钥置换为 48 位后，结果存储在名为 z[48] 的数组中，该数组保存 48 位密钥。置换操作完成后，下一步会自动开始，将 48 位置换后的密钥存储到另一个名为 key1[16][48] 的数组中。该数组保存所有 16 个密钥，每个密钥的大小均为 48 位。

## 5.5.9 Encrypt(char *) 函数

接下来是处理明文的部分，明文即待加密的实际消息。在此情况下，明文也具有 64 位；整个消息/明文被分成 64 位的块。

```
1.        char* DES::Encrypt(char *Text1) {
2.        int i,a1,j,nB,m,iB,e,K,K,B[8] ,n,
            t,d,round, mc = 0;
3.        char *Text = new char[1000];
4.        strcpy(Text,Text1);
5.        i = strlen(Text);
6.        a1 = i%8;
7.        if(a1 != 0)
8.        for(j = 0; j<8-a1;
            j++,i++) Text[i] = ' ';
            //add padding bits with
            space
9.
10.       Text[i] = '\0';
11.       for(iB = 0,nB = 0,m = 0;
12.       m<(strlen(Text)/8); m++){
13.       //Repeat for Textlength/8
14.       times.
12.       for(iB = 0,i = 0; i<8;
13.       i++,nB++){
14.       n = (int)Text[nB];
```

