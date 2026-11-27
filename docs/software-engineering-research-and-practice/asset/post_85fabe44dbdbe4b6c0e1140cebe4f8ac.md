
The two figures below give scatterplots of D (S) vs. LOC and D (S) vs. M.

![](img/c6b1bfa9df48bd78e0ae00d345623c12_188_0.png)

Figure 4 Scatterplot of LOC vs. D (S)

![](img/c6b1bfa9df48bd78e0ae00d345623c12_188_1.png)

Figure 5 Scatterplot of M vs. D (S)

## 6.2 Beauty analysis

In this section we give results of the beauty analysis using the beauty factor, B. The table below gives the frequencies of the different beauty factors when de-beautifying and their correlations with LOC and M.

### Table 3 Beauty factors for de-beautifying treatments

| | Frequencies | | | \(\rho\) | |
|---|---|---|---|---|---|
| Treatment | B<0 | B=0 | B>0 | B v. LOC | B v. M |
| Random indents N=20 | 25 | 1 | 1,017 | -0.02 | -0.03 |
| Random indents N=40 | 11 | 0 | 1,032 | 0.03 | 0.02 |
| Remove indents | 991 | 12 | 40 | -0.54 | -0.57 |
| De-comment | 137 | 217 | 689 | 0.20 | 0.04 |
| Non-mnemonic | 103 | 188 | 752 | 0.41 | 0.45 |

Dividing B<0 and B>0 as Bernoulli trials according to interpretations of the beauty model in Section 4, each interpretation is statistically significant with P<10%.

### Table 4 Beauty factors for beautifying treatments

| | Frequencies | | | \(\rho\) | |
|---|---|---|---|---|---|
| Treatment | B<0 | B=0 | B>0 | B v. LOC | B v. M |
| GNU style | 812 | 121 | 110 | -0.44 | -0.49 |
| K&R style | 922 | 0 | 121 | -0.42 | -0.49 |
| BSD style | 712 | 0 | 331 | -0.42 | -0.47 |
| Linux style | 955 | 0 | 88 | -0.45 | -0.54 |
| Re-comment | 448 | 0 | 595 | 0.02 | 0.04 |
| Mnemonic | 697 | 255 | 91 | -0.29 | -0.28 |

Each treatment here is similarly statistically significant with P<10%. The exception is re-comment, which does not improve the aesthetic appeal with P≈10%.

## 7 Discussion

### 7.1 Correlation matrix

The correlation matrix of Table 2 and the scatterplot of Figure 3 confirm that LOC and M are strongly correlated with each other as Hatton [41] had found. However, there are only weak correlations of LOC with D and M with D. Indeed, scatterplots in Figure 4 and Figure 5 are generally flat. This suggests LOC and M are related to D but they are not proxies for D. We note furthermore that since fractals are by definition scale invariant, unlike LOC and M, the measure D is insensitive to file size. In other words, Table 2 suggests that D is a more robust measure than LOC and M.

### 7.2 De-beautifying treatments

Referring to Table 3, the data shows that de-beautifying treatments generally does not improve the aesthetic appeal since generally B>=0. The exception is removing indentation where B<0. However, as Coleman and Gandhi [7] found, removing indents is a contrarian indicator and thus, removing indentation does not add aesthetic appeal.

As for the correlations in Table 3, the data indicates that B vs. LOC and B vs. M have virtually no relation when randomizing indentation. This agrees with consonance since by definition there is no pattern to random indentation. However, removal of indentation is moderately anti-correlated in both LOC and M in relation to B. To account for this, we refer to Hindle, Godfrey, and Holt [50] who showed that indentation is strongly correlated with M. In other words, higher M implies deeper nesting and, consequently, more indentation to remove. Consequently, no indentation and aesthetic appeal tend to work in opposite directions, which is consistent with experience and anecdotal prescriptions in style guides [7]. Table 3 offers statistical support for this conclusion.

The aesthetic appeal of removing comments is not correlated with M, which we would expect since there is no functional code in comments. However, removing comments is weakly correlated with LOC. We don't believe this difference between LOC and M is meaningful for practical purposes. Yet we note for reference that sometimes there is code or pseudo code in comments, that is, codes that have been commented-out and remain in the source for documentation and/or legacy purposes.

Non-mnemonic refactoring and software complexity (the last row in Table 3) are moderately correlated which seemed to us initially surprising. Yet we would expect more decision points tend to involve more names (i.e., variables). In other words, there are more high frequency long names to shorten if there are more decisions; hence the code might be more aesthetically appealing if those names were more mnemonic (e.g., longer).

### 7.3 Beautifying treatments

Referring to Table 4, we first note that B is negatively correlated with LOC and M except when adding comments (i.e., re-comment), which we discuss below. In other words, while increasing aesthetic appeal doesn't necessarily reduce software complexity, the negative correlations of LOC and M with GNU, K&R, BSD, Linux, and mnemonic style changes suggest beauty and software complexity are incompatible. This comports with longstanding advice of style guides; namely, there is virtue in brevity and simplicity [3].

Non-mnemonic refactoring (Table 3) and mnemonic refactoring (Table 4) are virtually opposites of one another in terms of beauty, which is what the model predicts. That there are more counts where B=0 for mnemonic suggests the analysis identified more longer names to de-beautify than shorter names to beautify. However, the difference (217 vs. 255) is not statistically significant (P=0.92).

The other case where there is B=0 frequency count is GNU styling. It agrees with our expectations since the GNU Core Utilities is a GNU project presumably following the GNU style guide. Thus, we would expect S=5 and consequently B=0. That this is unique among the indent styles is confirmation that beauty factors detect the GNU style where we expect to find it. Yet, approximately 78% of files do not conform to GNU style which is something needing further consideration. Perhaps the issue is a matter of degree in which B is smaller for GNU style compared to the other styles, as we would expect. Indeed, this is what the data shows in Table 5 below: the median B (in decibels) for GNU style is closest to zero than the other styles.

### Table 5 Median B by style in decibels

| Style | dB |
| :--- | :--- |
| GNU | -0.034 |
| K&R | -0.096 |
| BSD | -0.041 |
| Linux | -0.127 |

A further interpretation of B might be as a quantitative style checker. While a detailed comparison of GNU, K&R, BSD and Linux styles is beyond the scope of our study, Table 5 suggests the GNU Core Utilities diverge least from the GNU style, which again is what we expect. Furthermore, that observed style in actual source code of the test bed diverges most from the Linux style and least from the BSD style seem to us consistent with general but reasonable interpretations of recommendations in the respective style manuals [43, 44, 45].

As for comments, removing them does not appear to improve source beauty (Table 3) but neither does adding them (Table 4). This finding is at odds with advice in most style guides. Yet it is consistent with model predictions. Namely, comments tend to affect code layout in a random manner, just as random indentation. From this we conclude (1) reading code and appreciating it are not the same; and 2) a more reliable way to improve aesthetic value may be through mnemonics or "self-documenting" style, which Tables 3 and 4 show are correlated in common sense directions with LOC and M.

## 8 Conclusions

We have shown that software complexity, namely, LOC and M, are related to beauty factors but they are also different. The question remains about readability and beauty. In manipulating comments, we identified indirect evidence that readable code and beautiful codes are not necessarily the same things. Future research needs to investigate this question. Future work might also look into the alternate interpretations of beauty factors. We only looked at the C language and at that, the GNU/Linux repository. Future research will study other languages and repositories to understand how the fractal dimension and beauty factors relate to them.

## 9 References

- [1] Donald E. Knuth. The Art of Computer Programming, Vols 1-4A, Addison-Wesley, 2011
- [2] Donald E. Knuth. "Computer Programming as an Art," Communications of the ACM, 17 (12), 1974
- [3] Brian Kernighan and P.J. Plauger. The Elements of Programming Style, McGraw Hill, 1978
- [4] Oracle, Inc. "cb – C program beautifier", https://docs.oracle.com/cd/E24457_01/html/E22003/cb.1.htm, retrieved 28 April 2016
- [5] Brian Kernighan and Dennis Ritchie. The C Programming Language, Prentice Hall, 1978
- [6] Carlo Wood, Joseph Arceneaux, Jim Kingdon, and David Ingamells. "Indent", edition 2.2.10, for Indent Version 2.2.10, 23 July 2008, https://www.gnu.org/software/indent/manual/indent.pdf, retrieved 28 April 2016
- [7] Ron Coleman and Pritesh Gandhi. "Fractal Analysis of Good Programming Style", Proceedings Second International Conference on Computer Science & Engineering, Dubai, UAE, 28-29 Aug 2015
- [8] Heinz-Otto Peitgen and P.H. Richter. The Beauty of Fractals, Springer, 1986
