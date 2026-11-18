
The false positive rate of a bloom filter depends on the filter size, the pattern size and the number of hash functions. Generally, we assume that the hash functions used in a bloom filter are independent and uniformly distributed. Given a bloom filter, the false positive rate goes up in general when the filter size gets smaller or the pattern size increases. If the filter size and the pattern size are fixed for a bloom filter then the theoretical optimal false positive rate can be determined and hence the optimal amount of hash functions for this filter will be decided too. We will explain how to do this calculation later on. But changing the number of hash functions at this point, no matter if we increase or decrease the number, will only get us a worse result. In the rest of this paper we use m, n and k to refer to the filter size, the pattern size and the number of hash functions respectively, in order to formulate the problem and give a better understanding of this paper.

```
p = (1 - e^{\frac{-kn}{m}})^k \quad (1)
k = \frac{m}{n} \ln 2 \quad (2)
```

As generally known, the false positive rate can be calculated by equation (1). In general, however, m and n can be decided at the beginning of the design phase. Because the pattern size is given according to an application, as long as one has enough memory to allocate then a bloom filter can be created, and thus the optimal value of k can be derived by equation (2). For this value of k and corresponding m and n, it can guarantee for a bloom filter a theoretical optimal false positive rate. But we note that in practical implementation k will round to a nearest integer.

## 4 Pre-Filtering Scheme

The lesson we learned from previous work is that the false positive rate of bloom filters can be reduced by improving the hash functions quality or manipulating on the hash function set. However, as mentioned above, they have to pay the price for getting the advantage of lowering false positive rates. In order to avoid additional hashing operations and lookups, we come up with an idea in the other direction that is pre-filtering. As shown in Figure 1, to implement this idea we will first sort S and subsequently find out the size of its universe. Next, we divide this universe into different parts. Each part can be seen as a bucket. For the time being, to decide whether a pattern will belong to which bucket we first convert the pattern to an integer, if it is necessary, and then we simply apply a division function to it and get an index value. This index indicates which bucket will be marked to represent a range of concerned part. Note that if there is more than one pattern marking the same bucket, the bucket remains the same. After this setup, then we have a set of buckets to stand for how S distributes over its universe roughly. When filtering the input, we use the same division function on it to see which bucket it will refer to. If the reference bucket is marked then the input element might be a suspect and moved to the bloom filter check, otherwise we can just drop it and continue to the next one.

![](img/207b1156b3e1975e9436d1783250becc_67_0.png)

Fig. 1: Pre-filtered bloom filter

It is important to mention that this pre-filtering scheme will consume some memory from a bloom filter. Let s(bk) represent the size of the buckets in the bitmap implementation. When combining this scheme with a bloom filter, the size of the bloom filter part will then become m - s(bk) and obviously the false positive rate of the reduced memory bloom filter will then increase. Refer to Table 1 as an example, to find out the best combination for m = 8000 and n = 1000 we can just run some experiments by increasing the size of buckets for certain amount at each time, in order to get the ratio of marked buckets in each experiment. After that, the theoretical false positive rate of PPBF in the worse case can then be derived by calculating the product of the ratio of marked buckets and the theoretical false positive rate of the bloom filter. Note that, the worse case in here means that the input fully covers the universe of S. As shown in Figure 2(a), the optimal s(bk) can be found for this problem since there is a trade-off between the size of s(bk) and of m - s(bk) in PPBF. Furthermore to verify if this scheme works in real life, we also did some experiments on PPBFs from Table 1 with 100 input files, each having 4 x 10^8 bytes of pseudorandom string in hexadecimal format. As shown in Figure 2(b), the line follows the same kind of trend as the one in Figure 2(a) but the results of false positive rates are decreased drastically.

According to the results in Table 2, in comparison to a standard bloom filter and the work of [14], our pre-filtering scheme helps a lot in reducing false positives. The problem of PPBF is that the distribution of S in its universe will influence the quality of pre-filtering when using a division function on the universe. So hereby we would like to point out that when designing a function for the pre-filtering scheme, the distribution of S in its universe should be considered and this could be an open problem to address.

| Bucket size | Bloom filter size | Ratio of marked bucket | FPR (Theo.) | Pre-filtered bloom filter FPR (Theo.) | Pre-filtered bloom filter (Run-time) |
|---|---|---|---|---|---|
| 500 | 7500 | 0.876 | 0.0273 | 0.0239 | 5.1 x 10^-4 |
| 1000 | 7000 | 0.64 | 0.0347 | 0.0222 | 5.0 x 10^-4 |
| 1500 | 6500 | 0.4987 | 0.0445 | 0.0222 | 5.0 x 10^-4 |
| 2000 | 6000 | 0.4015 | 0.0561 | 0.0225 | 5.2 x 10^-4 |
| 2500 | 5500 | 0.3404 | 0.0713 | 0.0243 | 5.4 x 10^-4 |
| 3000 | 5000 | 0.2937 | 0.0919 | 0.027 | 6.2 x 10^-4 |
| 3500 | 4500 | 0.2534 | 0.1152 | 0.0292 | 6.7 x 10^-4 |
| 4000 | 4000 | 0.2245 | 0.1469 | 0.033 | 7.7 x 10^-4 |

![](img/207b1156b3e1975e9436d1783250becc_68_0.png)

Table 2: Experiment results of standard bloom filter, partitioned hashing scheme and pre-filtered bloom filter in regard to false positive rate

| Standard bloom filter | Partitioned hashing | Pre-filtered bloom filter |
|---|---|---|
| 0.0216 | 0.0178 | 0.0005 |

## 5 Experiment

In order to verify our idea, we first find the optimal s(bk) for each experiment to create PPBFs. Then we compare our results with standard bloom filter, the power of two choices (PTC) bloom filter and the partitioned hashing (PH) approach. For the results of our idea in this section, we ran the experiments with 100 input files and each has 4 x 10^8 bytes of pseudorandom string in hexadecimal format. The pattern set we used throughout the experiments is ClamAV signatures and we used 10000 patterns for each case. Table 3 shows the configuration parameters of our implementations. The comparison of experiments are shown in Table 4. In the table, it shows that our idea outperforms the others when m/n = 8, however when the ratio of m/n becomes higher our improvements start to lower down. The reason behind this, is because our pre-filtering scheme is not scalable so that the gain is not that much for high m/n cases. However, our idea is suitable for certain applications which have limited amount of memory as shown in a lot of patterns to check. For example when m/n = 8 and n = 1000, as shown in Table 5, the false positive rate of PPBF gets extremely low in comparison with other approaches. In this case, PTC did not provide a result with respect to this experiment setting; hence its column in the table indicates not available.

Table 3: Configuration parameters of pre-filtered bloom filter

| Parameter | m/n = 8 | m/n = 16 | m/n = 32 |
|---|---|---|---|
| Bucket size | 15000 | 10000 | 15000 |
| k | 5 | 10 | 21 |

Table 4: False positive rate of standard, power of two choices, partitioned hashing, pre-filtered bloom filters when n = 10000

| Methods | m/n = 8 | m/n = 16 | m/n = 32 |
|---|---|---|---|
| Standard | 0.0216 | 4.59 x 10^-4 | 2.11 x 10^-7 |
| PTC | 0.0122 | 1.58 x 10^-4 | 5.35 x 10^-7 |
| PH | 0.0098 | 1.13 x 10^-4 | 1.66 x 10^-8 |
| PPBF | 0.0047 | 1.06 x 10^-4 | 4.51 x 10^-8 |

Table 5: False positive rate of standard, power of two choices, partitioned hashing and pre-filtered bloom filters when n = 1000. The configuration parameters of pre-filtered bloom filter are bucket size = 1500 and total k = 5.

| Methods | m/n = 8 |
|---|---|
| Standard | 0.0216 |
| PTC | N/A |
| PH | 0.0178 |
| PPBF | 4.90 x 10^-4 |
