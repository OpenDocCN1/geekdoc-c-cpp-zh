# 6.7 Key Expansion Example

Let us assume that the secret key shared between two parties is aes 128 pass key, which is 128 bits long. Therefore, Nk is 4, Ns is 4, and N is 10 for this key length. A hexadecimal representation of the key is shown in Figure 6.6.

This key is utilized to expand the key to Nk × (Nc + 1) bytes, which is 44 bytes in this example. A detailed description of the steps is presented in previous sections. In this section, we demonstrate how the round key for the first round, i.e., w[4, 7], can be calculated while w[0, 3] is given. From Figure 6.6, we get

```
w[0] = 1A91F720
w[1] = 5E456706
w[2] = A25B66DE
w[3] = 5F145988
```

| W[] | W[i-1] OR TEMP | AFTER ROTWORD | AFTER SUBWORD | RCON[i] | AFTER XOR WITH RCON | AFTER W[i-4] | W[i] = TEMP XOR W[i-4] |
|---|---|---|---|---|---|---|---|
| 4 | 5F145988 | 1459885F | FACB4CACF | 1000000 | EACB4CACF | 1A91F720 | E15A33EF |
| 5 | E15A33EF | 5A33EFE1 | EC3D0FF8 | 1000000 | AEC3D0FF8 | 5E456706 | BFF154E9 |
| 6 | BFF154E9 | 1F54E9BF | C0201E08 | 1000000 | D0201E08 | A25B66DE | 10D43237 |
| 7 | 10D43237 | 4432371D | 1B239444 | 1000000 | 0B239444 | 5F145988 | 42506BBF |

By repeating the similar procedures, the remaining words of the expanded key are generated.

# 6.8 Encryption

In AES, a plaintext has to travel through Nc number of rounds before producing the cipher. Again, each round comprises four different operations. One operation is permutation and the other three are substitutions. They are (1) SubBytes, (2) ShiftRows, (3) MixColumns,

| 1A | 5E | A2 | 5F |
|---|---|---|---|
| 91 | 45 | 5B | 14 |
| F7 | 67 | 66 | 59 |
| 20 | 06 | DE | 88 |

Figure 6.6 Hex value representations of the secret key.