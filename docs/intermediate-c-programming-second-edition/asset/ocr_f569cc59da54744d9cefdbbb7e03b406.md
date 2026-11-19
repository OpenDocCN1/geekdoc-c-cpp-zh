# Chapter 27

# Huffman Compression

Section 20.5 introduced binary trees through the example of binary search trees. This chapter describes another way to use binary trees in a popular compression method called Huffman Compression or Huffman Coding. Huffman Coding was developed by David Huffman in the early 1950s. After several decades, the method is still widely used as one of the best compression algorithms.

# 27.1 Variable-Length Coding

The American Standard Code for Information Interchange (ASCII) is a fixed-length representation using 8 bits for each letter, even though some letters (such as e and s) are more common than some others (such as q and z). In contrast, Huffman Compression uses variable-length representations. If a letter appears often, then it uses fewer bits. If a letter appears rarely, then more bits are used. The average length of all letters is shorter and the information is compressed. Huffman Coding is lossless compression because the original data can be fully recovered. Lossy compression means the original data cannot be fully recovered. Lossy compression may achieve higher compression ratios than lossless compression and is useful when full recovery of the original data is unnecessary. Lossy compression is commonly used to compress images because the loss may be subtle and cannot be detected by human eyes. JPEG is an example of lossy compression. The compression ratio is defined as:

Size of uncompressed file / Size of compressed file (27.1)

This chapter uses Huffman Coding to compress articles written in English. Given a set of letters (or symbols or numbers) and their occurrences, Huffman Coding is optimal because Huffman Coding uses the fewest bits on average.

Huffman compression uses variable-length coding of letters with the following principles: (1) If a letter does not appear in the data, no code is created for this letter. (2) Suppose x and y are two letters; cx and cy are the codes for x and y. If x occurs more often than y, then |cx| <= |cy|, meaning that the length of cx is no greater than the length of cy. Please notice that it is possible their codes have the same length, i.e., |cx| = |cy|; |cx| = |cy| does not imply that the two letters have the same occurrences. Moreover, |cx| < |cy| does not imply that x occurs more often than y (they may have the same occurrences). (3) No code is a prefix of another. This is the definition of prefix: Suppose c1 = a1a2...am and c2 = b1b2...bn are two codes. If c1 is a prefix of c2, then m <= n and a1 = b1, a2 = b2, ... am = bm. In variable-length codes, a prefix is not allowed; otherwise, ambiguity occurs.

Consider a file with only eight letters: a, b, c, d, e, f, g and h. To encode these letters, only 3 bits are sufficient because 2^3 = 8. That means that each character can be assigned to a unique 3-bit sequence. Next consider the situation when the letters' occurrences are quite