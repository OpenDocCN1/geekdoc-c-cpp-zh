
reported in the literature. Forrest et al. have contributed significantly to apply biological concepts to improving security in computer systems [7]. They stated that diversity can reduce the impact of security vulnerabilities and also proposed some general approaches to increasing diversity by avoiding unnecessary consistency. In [14] [18], the authors showed that diverse operating systems can statistically reduce software vulnerabilities and improve intrusion tolerance of the information system. Han and his coauthors studied effectiveness of software diversity for protecting system security and proposed an approach to choosing optimal combination of different operating systems.

The aforementioned works indicate that diversity of software in an information system, especially the diversity operating systems adopted by the hosts and servers in the system, has a significant impact on system security. Therefore, it is desirable to have a simple method to measure software (operating system) diversity for a software ecosystem. Such a measurement provides an indicator that can be used by the system designers and administrators to evaluate the current level of diversity; thus obtaining an insight about the tolerance that the system may have to security vulnerabilities and compromise.

In ecological systems, it is common to use Shannon-Wiener index as a measurement of community diversity and thus the stability of the ecosystem. The similarity between an ecological system and a software ecosystem inspires us to explore the application of Shannon-Wiener index to measure software diversity in this paper in order to obtain an indicator for system diversity and obtain some insights about system tolerance to security vulnerabilities.

Specifically we make the following contributions in this paper. We explore applicability of the Shannon-Wiener index method, which was originally for measuring diversity of ecological systems, to evaluate diversity of software systems in this paper. Then we apply this method to measure diversity of typical operating systems, especially for networking software ecosystems and uncover insights about how robust the studied systems are to resist security threats that are spread across the Internet.

In the rest of this paper, we will first give an introduction to the Shannon-Wiener method for measuring diversity in Section 2. Then in Section 3 we apply the Shannon-Wiener index to evaluate the diversity of operating systems for various software ecosystems and discuss the insights we obtain. We give conclusion remark and discuss possible future work directions in Section 4.

## 2. DIVERSITY MEASUREMENTS

In ecology, the most popular measurement of species diversity is based on information theory. The objective of information theory is to measure the amount of order (or disorder) contained in the system. Four types of diversity related data may be collected in a community: 1) the number of species, 2) the number of individuals in each species, 3) the places occupied by individuals of each species, and 4) the places occupied by individuals as separate individuals. In most community, only data in type 1 and 2 are obtained.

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

Let us look at an example:

Table 1. Species composition in community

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

```
D(A) = exp^{0.56233} = 1.7548
For data in Community C,
H(C) = - \sum_{i=1}^{4} (1/4) ln (1/4) = -ln (1/4)=ln(4),
D(C) = exp^{ln(4)} = 4
```

We have the value of 4 ENS (effective number of species), which is the maximum number with 4 species. The community C is much less diverse than community A.

system, Windows are the dominating operating systems, which causes a low diversity level thus presenting a higher risk for security.

## 3. DIVERSITY MEASUREMENT FOR DIFFERENT OPERATING SYSTEMS

In this section we apply Shannon-Wiener index to measure diversity of operating systems in a few types of typical information systems.

### 3.1 Desktop and Laptop Operating Systems

Table 2 gives the percentages of typical operating systems used for desktop and laptop computers. Based on data in Table 2 we can calculate the diversity index as

Table 2. Market shares of different operating systems for desktop and laptop computers (July, 2014) [10]

| Operating systems | Market share |
|---|---|
| Linux | 1.68% |
| Windows Vista | 3.05% |
| Mac OS X 10.9 | 4.12% |
| Windows 8 | 5.92% |
| Windows 8.1 | 6.56% |
| Windows XP | 24.82% |
| Windows 7 | 51.22% |
| Other | 2.65% |

### 3.2 Web Client Operating Systems

Table 3 gives the market share information about different types of operating systems for Web clients. The table shows that there are a variety of operating systems in this area, but currently Windows 7 is holding the largest market share, followed by Windows XP. Based on this table we can calculate the diversity index as

```
H = - \sum_{i=1}^{6} p_i ln(p_i) = -0.5928*ln(0.5928)-0.1853*ln(0.1853)-0.1727*ln(0.1727)-0.0286*ln(0.0286)-0.0151*ln(0.0151)-0.00479*ln(0.00479) = 1.116
D = e^1.116 = 3.0526
```

In the web client market, Microsoft Windows is the major operating system, followed by Linux and Apple operating systems. The effective diversity index value is 3.0526, which is much lower than the optimal value of 6.0 (basically just half of the ideal level). The obtained result implies that the Microsoft dominating market share in this area may potentially cause a software ecosystem that is fairly vulnerable to Internet-based security threats due to the low diversity. Therefore, from a security perspective, an organization might want to consider adopting more diverse operating system in an enterprise network; although this may implies more cost in system management.

Table 3. Web client operating systems [10]

| Operating systems | Percents |
|---|---|
| Microsoft Windows 7 | 59.28% |
| Linux Kernel based | 18.53% |
| Apple | 17.27% |
| Symbian S40 | 2.86% |
| Other | 1.5% |
| Blackberry | 0.479% |

### 3.3 The Operating Systems for Global Tablet Computers

Tablet computers become a significant OS market share category starting with Apple's iOS based iPad. There have been 170 million iPads sold as of October 2013 with 132 million iPads in 2012 and 2013 combined. There are 174 million Android and 5 million Microsoft based tablet devices at same time period. Table 4 gives data about market shares of different tablet computers, based on which we can calculate the diversity index as

```
H = - \sum_{i=1}^{8} p_i ln(p_i) = -0.0168*ln(0.0168)-0.0305*ln(0.0305)-0.0412*ln(0.0412)-0.0592*ln(0.0592)-0.0656*ln(0.0656)-0.2482*ln(0.2482)-0.5122*ln(0.5122)-0.0265*ln(0.0265)
= 0.0687+0.1064+ 0.1314+ 0.1673 + 0.1787+0.3459+0.3427+0.0962 = 1.4373
D = 4.2093
```

The diversity index is 4.2093, which is much lower than the optimal value of 8.0. We can see that in this software eco-
