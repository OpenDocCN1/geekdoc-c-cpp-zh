| | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| 1 | 3 | 2.903464745 | -.552977683 | -4.78764119 | -1.630565451 |
| 2 | -9.643650761 | 7.806451613 | 2.878001785 | 5.1085876 | 5.580422694 |
| 3 | 0 | -3.454023979 | -6.119229633 | -2.947200215 | 1.467932097 |
| 4 | 0 | 0 | 1.404136248 | -1.718528365 | -.9870601984 |
| 5 | 0 | 0 | 0 | -2.665126952 | -.771936536 |

| | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| 1 | 1 | -.414780677 | 0 | -.404776856 | 0 |
| 2 | 0 | -.414780677 | -.0368006164 | -.404776856 | -.8140997488 |
| 3 | 0 | -.414780677 | -.4871239484 | -.5692309155 | .5163752637 |
| 4 | 0 | -.5194756474 | -.8096135604 | -.0748449196 | .2647771074 |
| 5 | 0 | -.6221710168 | -.3253849235 | -.7117092905 | -.0221645595 |

Many applications use a Hessenberg decomposition in the process of finding another decomposition with more structure.

# Conformability

```
hessenbergd(A, H, Q):
input:
A: n x n
output:
H: n x n
Q: n x n

__hessenbergd(A, Q):
input:
A: n x n
output:
A: n x n
Q: n x n
```

# Diagnostics

__hessenbergd() aborts with error if A is a view.

hessenbergd() and __hessenbergd() return missing results if A contains missing values.

Karl Adolf Hessenberg (1904–1959) was born in Frankfurt am Main, Germany. He was an electrical engineer and gained degrees from the Technische Hochschule Darmstadt. His doctoral dissertation, approved in 1942, was on computation of the eigenvalues and eigensolutions of linear systems of equations. In concurrent work, he introduced what are now called Hessenberg matrices. The mathematician Gerhard Hessenberg was a near relative.