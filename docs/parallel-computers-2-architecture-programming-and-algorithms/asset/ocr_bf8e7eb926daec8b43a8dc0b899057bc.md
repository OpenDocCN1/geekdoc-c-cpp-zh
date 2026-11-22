then the resulting arrays are of the same rank as A, but have a range in the dimensions selected given by the mapping vector. The mapping produced may be one-to-many; however the values of the elements of the mapping vector must all lie within the range of the dimension in which it is used. Thus if A is an N x N array and IV and JV are vectors of range M, then all elements of IV and JV must be less than or equal to N, and (a) would give a N x M array and (b) an M x M array. Both are arbitrary mappings of the elements of A.

The other interpretation of this construct gives a projection over one or more dimensions of an array. This is a rank-reducing operation and is shown below using similar sequential constructs. Here however JV is an integer vector and JM an integer array, both of which define a slice of the array which is projected over the remaining dimensions:

+   (c) A(/J,JV(I))
+   (d) B(/J,JM(I,J))

The important point to notice here is that the index vector JV and index array JM have the same shape as the array slice they select, and are indexed in the same way. When using subscript elision there is no way to differentiate between the two uses of indirect indexing, as (c) and (d) yield the following parallel constructs

+   (c) A(,JV)
+   (d) B(,JM)

It can be seen that the syntax of the parallel construct given by (c) is identical to that given by (a), but they have completely different semantics. Here if A is an N x N array and B an N x N x N array, then JV must be an N-element vector and JM an N x N array. Both reduce the rank of the arrays they are indexing as if they were scalars; however, the slice obtained is not laminar but projected over the elided dimensions. Again the values of the elements of the index array must be less than or equal to the range of the dimension from which they select. These two techniques are illustrated in figure 4.3, for a 4 x 4 array.

It will be shown later that the projection variant of this structure, when used in conjunction with another construct, is able to emulate the general mapping technique. The obvious choice of semantics for this construct is therefore as a projection. This convention is adopted in all later examples, unless otherwise specified. This selection technique may be used in conjunction with other indexing techniques in other dimensions in the array, including other index arrays. However all indexed arrays must conform to the slice of the array produced. Thus TABLE (.,J,K) is a valid selection from TABLE, even if