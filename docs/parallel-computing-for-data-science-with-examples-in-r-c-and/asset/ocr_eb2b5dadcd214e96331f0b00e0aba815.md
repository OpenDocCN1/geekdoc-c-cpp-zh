# 12.1 Tiled Matrices

Parallel processing of course relies on finding a way to partition the work to be done. In the matrix algorithms case, this is typically done by dividing a matrix into blocks, often called tiles these days.

For example, let

```
A = \left( \begin{matrix} 1 & 5 & 12 \\ 0 & 3 & 6 \\ 4 & 8 & 2 \end{matrix} \right) \quad (12.1)
```

and

```
B = \left( \begin{matrix} 0 & 2 & 5 \\ 0 & 9 & 10 \\ 1 & 1 & 2 \end{matrix} \right), \quad (12.2)
```

so that

```
C = AB = \left( \begin{matrix} 12 & 59 & 79 \\ 6 & 33 & 42 \\ 2 & 82 & 104 \end{matrix} \right). \quad (12.3)
```

We could partition A as

```
A = \left( \begin{matrix} A_{11} & A_{12} \\ A_{21} & A_{22} \end{matrix} \right), \quad (12.4)
```

where

```
A_{11} = \left( \begin{matrix} 1 & 5 \\ 0 & 3 \end{matrix} \right), \quad (12.5)
```

```
A_{12} = \left( \begin{matrix} 12 \\ 6 \end{matrix} \right), \quad (12.6)
```

```
A_{21} = ( 4 \quad 8 ) \quad (12.7)
```