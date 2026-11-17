# # Data Filtering and Manipulation

# ## Introduction

Mathematica has robust capabilities for importing data by supporting many different file types and even applying semantic analysis to recognize data as real-world objects. Data can be imported for all types of analytical work, from computing statistics to creating visualizations. However, the data that is imported might not always be in the ideal structure for immediately working with it: there may be extraneous data that should be discarded, or missing data that should be filled in, or multiple datasets that may need to be combined together, to name just a few examples.

This chapter outlines the scope of Mathematica's data filtering and manipulation capabilities. These techniques can be used to reformat lists, extract values and prepare data for the next part of a workflow, like visualization.

# ## Extracting Parts of Datasets

The previous chapter outlined how Mathematica stores many imported data formats as lists. Once a dataset is defined as a list, parts of the dataset can be extracted for further analysis. The main command to extract part of a dataset is **Part**, which takes a list as its first argument and a position or a range of positions as its second argument. The following example returns the fourth element of the list.

```
Part[{1, 10, 100, 1000}, 4]
```

1000

The **Part** command is so commonly used that it has its own shortcut notation, `[[ ]]`. The following example is functionally identical to using the **Part** function, as in the preceding example.

```
{1, 10, 100, 1000}[[4]]
```

1000