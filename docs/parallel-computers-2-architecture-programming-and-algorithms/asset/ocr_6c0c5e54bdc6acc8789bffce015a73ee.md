# 4.2.7 The BSP vectoriser

The BSP compiler (Austin 1979) is a good example of the use of vectorising techniques. It was based on a great deal of experience obtained in this field at the University of Illinois. It analyses more than one level of nested loops and can perform certain order transformations on statements and DO loops. In addition to this, the compiler will vectorise loops containing first-order linear recurrences and also certain loops containing IF statements. The following examples of the vectorising capability of the BSP FORTRAN compiler are taken from Austin (1979). The vectorisation transformation is expressed in terms of BSP parallel constructs

```
C   LOOP CONTAINING AN IF STATEMENT
        DO 2 I = 1, N-1
          A(I,I+3:I) = A(I+1) + C(I)
2     CONTINUE
```

```
C   IF LOOP VECTORISED
        WHERE (A(I,I+3:I) A(I+1:N) = A(2:N) + C(1:N-1)
```

```
C   MULTI-STATEMENT CONDITIONAL
        DO 3 I = 1, N
          IF (A(I).LT.B(I)) GOTO 31
          C(I) = E(I) + 2
          D(I) = 0
31    GOTO 3
3     CONTINUE
```

```
C   MULTI-STATEMENT LOOP VECTORISED
        LOGICAL L(N)
        L = A(I,N).GE.B(I,N)
        WHERE(L)
          C(I,N) = E(I,N) + 2
          A(I,N) = 0
        ELSEWHERE
          D(I,N) = F(I,N)
        ENDWHERE
```

```
C   MULTI-STATEMENT LOOP WITH NON-VECTORISABLE RECURRENCE
        DO 4 I = 2, 100
          A(I) = R(I) + 1
          C(I) = B(I-1) + E(I)
          D(I) = C(I) + 1
          F(I) = C(I) + 2
4     CONTINUE
```

```
C   PARTIAL VECTORISATION
        A(21000) = B(21000) + 1
        DO I = 2, 100
          C(I) = D(I-1) + E(I)
          D(I) = C(I) + A(I)
          E(I) = F(I)
        F(2100) = D(2100) + 2
```

```
C   LOOP REQUIRING STATEMENT REORDERING
```