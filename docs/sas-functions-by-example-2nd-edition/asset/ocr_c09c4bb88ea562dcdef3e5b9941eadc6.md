| Listing of Data Set GENERATE |
| :--- |
| SUBJ HR SUBJ HR SUBJ HR SUBJ HR |
| 53 82 66 67 79 66 92 70 |
| 54 78 67 69 80 59 93 85 |
| 55 61 68 79 81 72 94 86 |
| 56 56 69 79 82 58 95 112 |
| 57 79 70 73 83 80 96 75 |
| 58 60 71 56 84 66 97 69 |
| 59 99 72 85 85 65 98 88 |
| 60 47 73 88 86 83 99 79 |
| 61 101 74 75 87 87 100 66 |
| 62 95 75 77 88 64 |
| 63 56 76 45 89 92 |
| 64 88 77 79 90 42 |
| 65 60 78 66 91 44 |

# A Function That Generates Random Numbers from a Wide Variety of Probability Distributions

Function: RAND

Purpose: To generate random numbers from any of dozens of probability distributions, including Uniform, Normal, and Binomial (see the following complete list).

This function can perform all the actions of RANUNI and RANNOR as well as the other probability distributions. You may want to use this function instead of either of the two alternatives, since developers at SAS Institute feel that it does a better job of generating random values than its predecessors. According to the SAS 9.2 Language Reference: Dictionary, Second Edition (2009):

The RAND function uses the Mersenne-Twister random number generator (RNG) that was developed by Matsumoto and Nishimura (1998). The random number generator has a very long period (219937 – 1) and very good statistical properties.