```
exit(1); } }
return(a2);
} /* i2falloc() */
/* * i2falloc() */
/* * */
/* Function: freeing 2d array */
/* */
void i2ffree(int** a2, unsigned int m)
{
 int i;
 for (i=0; i<m+i++) farfree(a2[i]);
 farfree(a2);
} /* i2ffree() */
/* * */
/* ok!d.c ends right here */
```

These functions are in the Chapter 7 folder of the CD attached to the book.

# 7.3 Examples

Advantages of the proposed clusterization quality criteria are demonstrated in the two data sets.

# 7.3.1 Example 1

**Fisher's Irises.** The iris data published by Fisher (1936) are widely used for examples in cluster analysis. The sepal length, sepal width, petal length and petal width were measured in millimeters for 150 iris specimens from each of three species, Iris setosa, Iris versicolor and Iris virginica (n = 150, m = 4, k = 3) (Table 7.2).

It is appropriate to represent clusterization results in diagrammatic form (Figure 7.6), namely to depict the values of the clusterization quality criterion J on plots, where the value range is measured in the 0z-direction; the number of k clusters is measured in the 0x-direction (from 1 to 6) and the number of m features in the 0y-direction (from 2 to 4). The GMDH-criteria generate a minimum in area k = 3.

# 7.3.2 Example 2

Parameters of the gross domestic product (GDP) measured during 40 years (1967–2007) for 192 countries of the world (Economic Research Service International Macroeconomic Data Set [37]).