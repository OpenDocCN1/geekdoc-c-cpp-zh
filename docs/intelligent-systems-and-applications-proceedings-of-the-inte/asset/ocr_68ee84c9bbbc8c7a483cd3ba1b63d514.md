$MAC(r_i) = H(K \| VKP)$ , (1)

where $VKP_i$ is the virtual primary key of the tuple $r_i$ in the relational database $R$, and $H(\cdot)$ is a cryptographic hash function. It is clear to see that, the secret key $K$ is so important in the proposed scheme, when it is used in both watermark insertion and detection phases. To avoid the malicious attackers' guessing, the secret key is calculated using Equation (2). In addition, the watermark $W$ is computed using Equation (3). In the proposed scheme, the watermark length $L$ should be long enough to make it difficult for attackers to guess the embedded watermark $W$.

$K = H(Name \| Version \| ID \| DB\_inf . [ ... ])$ (2)

$W = H(K \| H(DB\_inf \| Name \| Version \| ID [ ... ]) ,$ (3)

where $\|$ indicates the concatenation operation, $K$ is a the secret key, $Name$ is the name of the database; $Version$ is the version of the database; $ID$ is the database owner's identity; $DB\_inf.$ is the other database information (such as the number of attributes, the number of tuples of the relational database $R$); Table 1 shows all the related notations and parameters of our scheme.

**Table 1. Notations and parameters**

| Symbols | Description |
| :--- | :--- |
| $R$ | Original relational database |
| $RW$ | Watermarked relational database |
| $r_i A_j$ | Attribute $j$ of tuple $i$ in relational database $R$ |
| $VPK$ | The virtual primary key in the relational database |
| $K$ | A secret key |
| $F$ | In $F$ tuples, there is only one tuple to be selected for embedding watermark bit |
| $\alpha$ | Number of attributes in the relational database available for embedding the watermark |
| $L$ | The length of watermark $W$ |

# 2.2 Watermark insertion

In this section, the details of the watermark insertion phase are presented. The watermark bit_embedding algorithm describes the process of embedding one watermark bit into the textual attribute. When one tuple $r_i$ is selected for watermarking, the selected attribute is determined by calculating its index $j = MAC(r_i) \mod \alpha$. Then watermark bit_embedding algorithm is utilized to embed the watermark bit into the $W(r_i A_j)$ part of the selected textual attribute $r_i A_j$. The watermark_bit_embedding algorithm is shown as followings: