Watermark _bit_embedding algorithm:
Input: Watermark bit b, W[r_x A_x] part
Output: the watermarked value of W'[r_x A_x] part
Step 1: If b = 1, upper the first letter of W[r_x A_x] part.
Step 2: Otherwise (b = 0), use the lower case for the first letter of W[r_x A_x] part.
After the watermark W, which is generated in Equation (3), is available to be embedded into the relational database R, the watermark insertion algorithm is used to determine which tuples and attributes will be used to contain the watermark bit. The watermark insertion algorithm is shown below:

Watermark insertion algorithm:
Input: Relational database R, parameters F, α
Output: Watermarked relational database R_w, secret keys K
Step 1: Generate the embedding keys K using Equation (2).
Step 2: Generate watermark W using Equation (3), set L = |W|.
Step 3: Read tuple r from database R, generate the virtual primary key VKP_r for tuple r_x.
Step 4: If MAC(r_j) mod F = 0, this tuple is available for watermarking. Then, compute attribute index j = MAC(r_j) mod α. Determine the W[r_x A_x] part of r_x A_x, and the corresponding watermark bit b = W[mark_index], where mark_index = MAC(r_j) mod L. Then, implement the bit_embedding algorithm to embed b into W[r_x A_x] part.
Step 5: Repeat Steps 3 and 4 until all tuples in relational database R are processed.

In the watermark insertion algorithm, the MAC(r_j) value and secret parameters, i.e. F and α, are used to decide whether the current tuple and attribute will carry the watermark bit or not. Due to the use of the MAC(r_j) value, only the database owner knows how to compute secret key K and the values of the secret parameters, i.e., F and α. Therefore, the database owner can easily determine which tuple, and which attribute were used for watermarking. Conversely, attackers must guess the selected tuple and the selected attribute within the selected tuple, when he/she tries to weaken the embedded watermark. Note that the relational database sometimes allows the attributes to have a null value. If the null attribute occurs during watermark insertion, the attribute is treated as un-embeddable case, and it is left unchanged.

# 2.3 Watermark detection

Assume that the owner of the watermarked relational database R_w suspected a published database Q has been illegally copied from R_w. The set of tuples in Q can be a subset in R_w. The database owner can use the watermark detection algorithm to ex-