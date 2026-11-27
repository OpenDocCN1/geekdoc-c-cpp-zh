reported in the literature. Forrest et al. have contributed significantly to apply biological concepts to improving security in computer systems [7]. They stated that diversity can reduce the impact of security vulnerabilities and also proposed some general approaches to increasing diversity by avoiding unnecessary consistency. In [14] [18], the authors showed that diverse operating systems can statistically reduce software vulnerabilities and improve intrusion tolerance of the information system. Han and his coauthors studied effectiveness of software diversity for protecting system security and proposed an approach to choosing optimal combination of different operating systems.

The aforementioned works indicate that diversity of software in an information system, especially the diversity operating systems adopted by the hosts and servers in the system, has a significant impact on system security. Therefore, it is desirable to have a simple method to measure software (operating system) diversity for a software ecosystem. Such a measurement provides an indicator that can be used by the system designers and administrators to evaluate the current level of diversity; thus obtaining an insight about the tolerance that the system may have to security vulnerabilities and compromise.

In ecological systems, it is common to use Shannon-Wiener index as a measurement of community diversity and thus the stability of the ecosystem. The similarity between an ecological system and a software ecosystem inspires us to explore the application of Shannon-Wiener index to measure software diversity in this paper in order to obtain an indicator for system diversity and obtain some insights about system tolerance to security vulnerabilities.

Specifically we make the following contributions in this paper. We explore applicability of the Shannon-Wiener index method, which was originally for measuring diversity of ecological systems, to evaluate diversity of software systems in this paper. Then we apply this method to measure diversity of typical operating systems, especially for networking software ecosystems and uncover insights about how robust the studied systems are to resist security threats that are spread across the Internet.

In the rest of this paper, we will first give an introduction to the Shannon-Wiener method for measuring diversity in Section 2. Then in Section 3 we apply the Shannon-Wiener index to evaluate the diversity of operating systems for various software ecosystems and discuss the insights we obtain. We give conclusion remark and discuss possible future work directions in Section 4.

# 2. DIVERSITY MEASUREMENTS

In ecology, the most popular measurement of species diversity is based on information theory. The objective of information theory is to measure the amount of order (or disor-

der) contained in the system. Four types of diversity related data may be collected in a community: 1) the number of species, 2) the number of individuals in each species, 3) the places occupied by individuals of each species, and 4) the places occupied by individuals as separate individuals. In most community, only data in type 1 and 2 are obtained.

```
H' = -\sum_{i=1}^{s} p_i(\ln p_i) \quad (1)
```

where H' = information content of sample (bits/individual) = index of species diversity S = Number of species Pi = Proportion of total samples belonging to the i-th species.

Information content is a measure of the degree of uncertainty; therefore the greater is the value H', the stronger the uncertainty is.

The Shannon-Wiener index H' increases with the number of species in the community. In theory, it can reach a very large value. In practice, for biological communities, H' does not exceed 5.0 (Washington 1984). The theoretical maximum value is log(S), and minimum value (when N>>S) is log(N/(n-S)) (Fager 1972).

The true diversity is:

```
D(s) = exp^{H(s)} = exp^{\sum_{i=1}^{S} p_i \ln p_i} \quad (2)
D(S) = exp^{H(s)} = exp^{\sum_{i=1}^{S} p_i \ln p_i} = \sum_{i=1}^{S} (1/p_i^{p_i}) \quad (3)
```

The D value is equivalent species number.

The D value is equivalent species number.

Let us look at an example:

# Table 1. Species composition in community

| Species | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Community A | 0.25 | 0.75 | 0 | 0 |
| Community B | 0.1 | 0.2 | 0.3 | 0.4 |
| Community C | 0.25 | 0.25 | 0.25 | 0.25 |

Following the equation 2, we then get community A

```
H(A) = - \sum_{i=1}^4 p_i \ln(p_i) = - (1/4)\ln(1/4) - (3/4)\ln(3/4)
= 0.34657 + 0.21576 = 0.56233,
```