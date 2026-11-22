```
SUBROUTINE Gseid (a,b,n,x,max,es,lambda)
DOFOR i = 1, n
dummy = a_i,i
DOFOR j = 1, n
a_i,j := a_i,j/dummy
END DO
b_i = b_i/dummy
END DO
DOFOR i = 1, n
sum = b_i
DOFOR j = 1, n
IF i≠j THEN sum = sum - a_i,j*x_j
END DO
x_i=sum
END DO
iter=1
DO
sentinel = 1
DOFOR i = 1,n
old = x_i
sum = b_i
DOFOR j = 1, n
IF i≠j THEN sum = sum - a_i,j*x_j
END DO
x_i = lambda*sum + (1-lambda)*old
IF sentinel = 1 AND x_i ≠ 0. THEN
ea = ABS((x_i - old)/x_i)*100%
IF ea > es THEN sentinel = 0
END IF
END DO
iter = iter + 1
IF sentinel = 1 OR (iter ≥ imax) EXIT
END DO
END Gseid
```

# FIGURE 11.6 Pseudocode for Gauss-Seidel with relaxation.

to circumvent unnecessary calculations of error estimates once one of the equations exceeds the criterion.

# 11.2.4 Problem Contexts for the Gauss-Seidel Method

Aside from circumventing the round-off dilemma, the Gauss-Seidel technique has a number of other advantages that make it particularly attractive in the context of certain engineering problems. For example, when the matrix in question is very large and very sparse (that is, most of the elements are zero), elimination methods waste large amounts of computer memory by storing zeros.