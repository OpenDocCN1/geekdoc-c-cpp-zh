# FIGURE 13.8 Stack and Heap After Program Fragment in Fig. 13.7.

![](bbox=[0.37, 0.11, 0.82, 0.55])

string1, an array of integers accessed through array_of_nums, and an array of planets accessed through array_of_planets. Figure 13.8 shows memory as we reach the end of the fragment in Fig. 13.7.

# Returning Cells to the Heap

Execution of a call to the function free returns memory cells to the heap so they can be reused later in response to calls to calloc and malloc. For example,

```
free(lept);
```

returns to the heap the cell whose address is in lept, that is, the cell in which we stored a 'q' (see Fig. 13.5);

```
free(planetp);
```

returns the entire structure pointed to by planetp.

Often, more than one pointer points to the same memory block. For example, the following statements result in the situation pictured in Fig. 13.9.