found it efficient to target columns in the confusion matrix starting with the lowest precision. That column is shown here:

| | A |
|---|---|
| A | 0.80 |
| B | 0.11 |
| C | 0.20 |
| D | 0.06 |

Of the three off-diagonal elements in this column, the [A,C] element—corresponding to the misassignment of an element from class C to class A—was considered first since it had the greatest probability of any of the misclassifications. An expert feedback rule about one of the 64 features (the ratio of bands 2 and 7, in this case) was found to correctly reclassify 0.05 of the [A,C] elements to the correct [C,C] element, with lesser collateral reclassification. Collateral reclassification is the process by which other elements in the column are also, in this case incorrectly, reassigned to the column associated with the correct reclassification. In this case, 0.01 of each of the elements [A,A], [A,B], and [A,D] is reassigned based on the rules. The “A” and “C” columns are thus altered to the following after this rule is applied:

| | A | | | C |
|---|---|---|---|---|
| A | 0.79 | and | A | 0.09 |
| B | 0.10 | | B | 0.08 |
| C | 0.15 | | C | 0.64 |
| D | 0.05 | | D | 0.09 |

As can be seen from these columns, some reclassifications—in this case of [A,B] to [C,B] and [A,D] to [C,D]—do not affect the overall system accuracy. They do, however, assign a new set of inputs to column “C” and thus will change the nature of that column. This is important to note since a different set of expert rules may now prove relevant to that column. Regardless, incorporating these new columns, the overall confusion matrix now becomes

| Origin class \ Assigned class | A | B | C | D |
|---|---|---|---|---|
| A | 0.79 | 0.06 | 0.09 | 0.06 |
| B | 0.10 | 0.66 | 0.08 | 0.16 |
| C | 0.15 | 0.13 | 0.64 | 0.08 |
| D | 0.05 | 0.11 | 0.09 | 0.75 |

The precisions of the columns are now 0.725, 0.688, 0.711, and 0.714, respectively. The overall accuracy has improved to 0.710. Column “B,” with the lowest current precision, is next probed for expert rules using the 64 metrics collected. We continue along these lines until no further improvement in the overall accuracy of the confusion matrix is obtained after searching all four columns in order of increasing precision. Experience has shown that improvements