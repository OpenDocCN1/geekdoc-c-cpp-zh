```
R Note:

Script for testing to see whether the short program score and the free skate score are independent. We permute just one of the variables (Short) while leaving Free fixed.

N <- 9999
n <- nrow(Skating2010) # number of observations
result <- numeric(N)
observed <- cor(Skating2010$Short, Skating2010$Free)
for (i in 1:N){
  index <- sample(n, replace=FALSE)
  Short.permuted <- Skating2010$Short[index]
  result[i] <- cor(Short.permuted, Skating2010$Free)
}
(sum(observed <= result) + 1) / (N + 1) # P-value
```

# ## 9.5.2 Bootstrap Case Study: Bushmeat

Many species of wildlife are going extinct due to habitat loss, climate change, and hunting. Brashares et al. (2004) found evidence of a direct link between fish supply (in kg) and subsequent demand for bushmeat in Ghana. Table 9.2 and Figure 9.19 contain data of 30 years of local fish supply and biomass of 41 species in nature preserves.

# **TABLE 9.2** Bushmeat: Local Supply of Fish Per Capita and Biomass of 41 Species in Nature Preserves

| Year | Fish | Biomass | Year | Fish | Biomass | Year | Fish | Biomass |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1970 | 28.6 | 942.54 | 1980 | 21.8 | 862.85 | 1990 | 25.9 | 529.41 |
| 1971 | 34.7 | 969.77 | 1981 | 20.8 | 815.67 | 1991 | 23.0 | 497.37 |
| 1972 | 39.3 | 999.45 | 1982 | 19.7 | 756.58 | 1992 | 27.1 | 476.86 |
| 1973 | 32.4 | 987.13 | 1983 | 20.8 | 725.27 | 1993 | 23.4 | 453.80 |
| 1974 | 31.8 | 976.31 | 1984 | 21.1 | 662.65 | 1994 | 18.9 | 402.70 |
| 1975 | 32.8 | 944.07 | 1985 | 21.3 | 625.97 | 1995 | 19.6 | 365.25 |
| 1976 | 38.4 | 979.37 | 1986 | 24.3 | 621.69 | 1996 | 25.3 | 326.02 |
| 1977 | 33.2 | 997.86 | 1987 | 27.4 | 589.83 | 1997 | 22.0 | 320.12 |
| 1978 | 29.7 | 994.85 | 1988 | 24.5 | 548.05 | 1998 | 21.0 | 296.49 |
| 1979 | 25.0 | 936.36 | 1989 | 25.2 | 524.88 | 1999 | 23.0 | 228.72 |

2From Wikipedia: Bushmeat is the term commonly used for meat of terrestrial wild animals, killed for subsistence or commercial purposes throughout the humid tropics of the Americas, Asia, and Africa.