![](bbox=[0.3, 0.11, 0.72, 0.42])

FIGURE 4.4 An example of the selection from an 8 x 8 array using a logical vector LV.

the selection would give an object of the same rank, but with only those elements selected by the values 'true'. Similar techniques can be used to selectively update an array object. These are discussed in more detail later.

Shift indexing Strictly speaking this is not a selection mechanism; however as it is often implemented as an indexing technique it is included in this section for completeness. It is an alignment mechanism and can be used to shift or rotate array objects along a given dimension. A good example of its use is in mesh relaxation techniques (see §5.6.1), where each point on the mesh is updated from some average of its neighbouring points. The simplest case is where a point takes on the average values of its four nearest neighbours in two dimensions. This could be expressed as below, where the syntax is from DAP FORTRAN:

```
A = (A(,-) + A(-,) + A(-,) + A(,+))/4.
```

Every element of A is updated simultaneously from the four neighbouring elements, selected by shifting the array A left (+) and right (-) in each dimension. For the interior values of A, this is equivalent to the sequential code below.

```
M0 10 1'2; N-1
D0 10 1'2; N-1
10 ANER(1),D- (AC(11+D-1,A(CT-1+2-AC(1-1+2-AC(11+11*2-
```