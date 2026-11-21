# Table 8.1 List of the available operators for the reduction clause, along with the initial value of the reduction variable's private copies [3]. Since OpenMP 5.2 the minus ("-") operator is deprecated.

| Operator | Private copy initial value |
| :--- | :--- |
| +, -, *, |, || | 0 |
| *, && | 1 |
| & | 0xFFFF...FFF, i.e., all bits set to 1 |
| max | Smallest possible number that can be represented by the type of the reduction variable |
| min | Largest possible number that can be represented by the type of the reduction variable |

Note that localRes is defined outside the parallel region so it would be normally shared. However, by introducing the reduction clause on line 13, each thread creates a local copy of localRes, which is initialized to zero (the initial value depends on the reduction operation). Each thread accumulates its partial result in its local localRes copy. Upon termination of the parallel region, the operation specified in the reduction clause (addition in our example) is repeatedly applied to produce the final result, which is subsequently stored in the shared localRes.

The syntax of the reduction clause is:

```
reduction( reduction_identifier : variable_list)
```

where variable_list is a comma-separated list of variable identifiers and reduction_identifier is one of the following binary arithmetic and Boolean operators: +, -, *, &, &&, |, ||, ^, max, and min. The specified operator is applied between the private copies of the threads and the shared variable declared outside the parallel block, until a single value is obtained. The initial value of the private copies depends on the chosen operator, as shown in Table 8.1.

As an example of a different reduction operator, the following parallel for loop can be used to determine the maximum of an array of elements in parallel:

# Listing 8.8: Calculating the maximum of an array in parallel via reduction.

```
int maxElem = data[0];
#pragma omp parallel for reduction(max : maxElem)
for (int i = 1; i < sizeof(data) / sizeof(int); +++)
    if (maxElem < data[i])
        maxElem = data[i];
cout << "Maximum is : " << maxElem << endl;
```

The reduction operation is a really significant asset in a parallel program designer's toolbox. The mechanisms through which it can be implemented in parallel, plus more elaborate uses of it, are examined in Sections 5.11.3 and 10.4.3.