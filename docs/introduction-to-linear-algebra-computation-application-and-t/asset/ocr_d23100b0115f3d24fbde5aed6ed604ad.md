Proof 3.18 We show that if \( A \xrightarrow{op} B \) for some elementary row operation op, then rowsp(A) = rowsp(B). The result then follows by induction on k, where

\( A \xrightarrow{op_1} A_1 \xrightarrow{op_2} \dots \xrightarrow{op_k} B, \)

and \( op_1, op_2, \dots, op_k \) are any elementary row operations.

We will prove the statement for \( op = aR_i \) (\( a \neq 0 \)) and leave the verification for the other two elementary operations as an exercise. If \( r_1, \dots, r_i, \dots, r_m \) are the rows of A, then the rows of B are \( r_1, \dots, ar_i, \dots, r_m \). Hence, we need to show that

\(\text{span}(r_1, \dots, r_i, \dots, r_m) = \text{span}(r_1, \dots, ar_i, \dots, r_m).\)

First, take any \( u \in \text{span}(r_1, \dots, r_i, \dots, r_m) \). Then for some scalars \( a_1, \dots, a_m \) we have

\( u = a_1r_1 + \cdots + a_ir_i + \cdots + a_mr_m = a_1r_1 + \cdots + (a_i a^{-1})ar_i + \cdots + a_mr_m. \)

Thus, \( u \in \text{span}(r_1, \dots, ar_i, \dots, r_m) \). Second, take any \( u \in \text{span}(r_1, \dots, ar_i, \dots, r_m) \). Then for some scalars \( a_1, \dots, a_m \) we have

\( u = a_1r_1 + \cdots + a_i(ar_i) + \cdots + a_mr_m = a_1r_1 + \cdots + (a_i a)r_i + \cdots + a_mr_m. \)

Thus, \( u \in \text{span}(r_1, \dots, r_i, \dots, r_m) \).

Note, however, that the following statement is **not** true, namely, if A is equivalent to B, then colsp(A) = colsp(B). To see this, just look at the example of \( A = E_{11} \) and \( A \xrightarrow{R_1 \leftrightarrow R_2} B \). The column space of A is the x-axis, while the column space of B is the line y = x. There is, however, a relationship between the column spaces of equivalent matrices.

Lemma 3.10 Let \( A, B \in M_{mn} \) and assume that A is equivalent to B. Let \( c_1, \dots, c_k \) be any subset of the columns of A and \( d_1, \dots, d_k \) the corresponding columns of B. Then

i. \( c_1, \dots, c_k \) are linearly independent iff \( d_1, \dots, d_k \) are linearly independent.

ii. \( c_1, \dots, c_k \) form a basis for colsp(A) iff \( d_1, \dots, d_k \) form a basis for colsp(B).

Proof 3.19 To prove part i, set \( A_1 = [c_1 \cdots c_k] \) (represented in columns) and \( B_1 = [d_1 \cdots d_k] \) (represented in columns). Note that since A and B are equivalent, then so are A1 and B1. If \( c_1, \dots, c_k \) are linearly independent, by Theorem 3.4, \( A_1 X = \)