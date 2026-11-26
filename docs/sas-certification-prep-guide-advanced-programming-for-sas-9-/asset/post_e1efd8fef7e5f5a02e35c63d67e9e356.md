
## Removing Duplicate Observations Efficiently

The NODUPKEY option checks for and eliminates observations that have duplicate BY-variable values. If you specify this option, then PROC SORT compares all BY-variable values for each observation to those for the previous observation that was written to the output data set. If an exact match is found, then the observation is not written to the output data set.

The NODUPRECS option checks for and eliminates duplicate consecutive observations. However, unlike the NODUPKEY option, the NODUPRECS option compares all of the variable values for each observation to those for the previous observation that was written to the output data set. If an exact match is found, then the observation is not written to the output data set.

EQUALS | NOEQUALS is a procedure option that helps to determine the order of observations in the output data set. When you use NODUPRECS or NODUPKEY to remove observations from the output data set, the choice of EQUALS or NOEQUALS can have an effect on which observations are removed.

EQUALS is the default. For observations that have identical BY-variable values, EQUALS maintains the order from the input data set in the output data set. NOEQUALS does not necessarily preserve this order in the output data set. NOEQUALS can save CPU time and memory resources.

FIRST. LAST. processing in the DATA step can also be used to remove duplicate observations in a SAS data set.

Review the related comparative example:

- “Removing Duplicate Observations Efficiently” on page 841.

## Additional Features

Depending on your operating environment, you might be able to use additional sorting options, called host sort utilities. Host sort utilities are third-party sort packages. In some cases, using a host sort utility might be more efficient than using the SAS sort utility with PROC SORT.

SAS uses the values that are set for the SORTPGM=, SORTCUTP=, SORTCUT=, and SORTNAME= system options to determine which sort utility to use.

## Quiz

Select the best answer for each question. After completing the quiz, check your answers using the answer key in the appendix.

1. When the following program is submitted, what is the value of FIRST.Product_Line for the third observation in the data set Work.Products?

```sas
data new.products;
set work.products;
by product_line notsorted;
run;
```

### Table 23.20 SAS Data Set Work.Products

| Obs | Product_Line | Product_Name | Supplier_Name |
|---|---|---|---|
| 1 | Children | Kids Children's Fleece Hat | 3Top Sports |
| 2 | Children | Ski Jacket w/Removable Fleece | Scandinavian Clothing A/S |
| 3 | Clothes & Shoes | Tyfoon Linen Pants | Typhoon Clothing |
| 4 | Clothes & Shoes | Watchit 120 Sterling/Reflective | Eclipse Inc |
| 5 | Clothes & Shoes | Money Belt, Black | Top Sports |

- a. 1
- b. 3
- c. 0
- d. Clothes & Shoes

2. Which option is used with the SORT procedure to store only the BY variables and the observation numbers in temporary files?

- a. NOTSORTED
- b. GROUPFORMAT
- c. TAGSORT
- d. SORTEDBY=

3. Which of the following is not an advantage of BY-group processing with an index that is based on the BY variables?

- a. The data can be sequenced without using the SORT procedure.
- b. There is no need to re-sort a data set when observations are modified or added.
- c. It is generally more efficient than reading a sorted data set sequentially.
- d. The data can be sequenced by different variables if multiple indexes are used.

4. Which SORT procedure option compares all of the variable values for each observation to those for the previous observation that was written to the output data set?

- a. NODUPKEY
- b. NODUPRECS
- c. EQUALS
- d. NOEQUALS

5. What happens if the workspace that is required for completing a sort is less than or equal to the value that is specified in the SORTSIZE= system option or procedure option?

- a. CPU time is increased.
- b. I/O is increased.
- c. The entire sort can take place in memory.
- d. A temporary utility file is created in the Work directory or in a mainframe temporary area.

## Chapter 24 Querying Data Efficiently

- Overview . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 861
- Introduction . . . . . . . . . . . . . . . . . . . . . . . . . . . . 861
- Objectives . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 861
- Prerequisites . . . . . . . . . . . . . . . . . . . . . . . . . . . 862

- Using an Index for Efficient WHERE Processing . . . . . . . . . . . 862
- Overview . . . . . . . . . . . . . . . . . . . . . . . . . . . . 862
- Accessing Data Sequentially . . . . . . . . . . . . . . . . . . 864
- Example . . . . . . . . . . . . . . . . . . . . . . . . . . . . 864
- Accessing Data Directly . . . . . . . . . . . . . . . . . . . . 864
- Example . . . . . . . . . . . . . . . . . . . . . . . . . . . . 864
- Benefits and Costs of Using an Index . . . . . . . . . . . . . 865
- How SAS Selects an Access Method . . . . . . . . . . . . . . . 865

- Identifying Available Indexes . . . . . . . . . . . . . . . . . . 865
- Overview . . . . . . . . . . . . . . . . . . . . . . . . . . . . 865
- Example: Identifying One Available Index . . . . . . . . . . . 866
- Example: Identifying Multiple Available Indexes . . . . . . . 867
- Compound Optimization . . . . . . . . . . . . . . . . . . . . 867
- Example: Composite Index That Can Be Used to Optimize Multiple Conditions . . . . . . . . . . . . . . . . . . . . 868
- Example: Composite Index That Can Be Used to Optimize One Condition . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 868
- Example: Composite Index That Cannot Be Used for Optimizing . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 868

- Identifying Conditions That Can Be Optimized . . . . . . . . . . 869
- Requirements for Optimizing a Single WHERE Condition . . . . 869
- WHERE Conditions That Cannot Be Optimized . . . . . . . . . . 870
- Requirements for Compound Optimization . . . . . . . . . . . . 871
- Example: Compound Optimization . . . . . . . . . . . . . . . . 871

- Estimating the Number of Observations . . . . . . . . . . . . . 871
- Overview . . . . . . . . . . . . . . . . . . . . . . . . . . . . 871
- Printing Centile Information . . . . . . . . . . . . . . . . . . 872
- Example . . . . . . . . . . . . . . . . . . . . . . . . . . . . 872

- Comparing Probable Resource Usage . . . . . . . . . . . . . . . 874
- Overview . . . . . . . . . . . . . . . . . . . . . . . . . . . . 874
- How SAS Compares Resource Usage . . . . . . . . . . . . . . . 874
- Factors That Affect I/O . . . . . . . . . . . . . . . . . . . . 874
- Subset Size Relative to Data Set Size . . . . . . . . . . . . . 875
- Number of Pages in the Data File . . . . . . . . . . . . . . . 875
- Order of the Data . . . . . . . . . . . . . . . . . . . . . . . 875
- Cost to Uncompress a Compressed File for a Sequential Read . . 876
- Other Factors That Affect Resource Usage . . . . . . . . . . . 876

- Deciding Whether to Create an Index ........................ 876
- Guidelines for Deciding Whether to Create an Index .................... 876
- Example: Selecting Subsets of Various Sizes from Data Sets of Various Sizes .... 877
- Query 1: Small Subset from a Large Data Set ............................ 878
- Query 2: Large Subset from a Large Data Set ............................ 878
- Query 3: Small Subset from a Small Data Set ............................ 878
- Using the Options IDXWHERE= and IDXNAME= to Control Index Usage ........ 879
- Specifying MSGLEVEL=1 to Determine Whether SAS Is Using an Index ........... 879
- Example: Using IDXWHERE=NO to Prevent Index Usage ...................... 879

- Comparing Procedures That Produce Detail Reports .................... 880
- Overview .................................................................... 880
- Example: Using PROC PRINT and PROC SQL to Create Detail Reports ........ 881
- Report 1: Simple Detail Report ........................................... 881
- Report 2: Subset Detail Report ........................................... 881
- Report 3: Sorted Detail Report ........................................... 882
- Report 4: Sorted Subset Detail Report .................................... 882

- Comparing Tools for Summarizing Data .............................. 883
- Overview .................................................................... 883
- Comparing Resource Usage across Summarizing Tools ...................... 884
- Comparative Example: Displaying Summary Statistics for One Class Variable . 884
- Using PROC MEANS to Display Summary Statistics for Combinations of Class Variables ............................................ 886
- Comparing Resource Usage across Three Techniques for Using PROC MEANS ............................................................ 887
- Using a Basic PROC MEANS Step to Combine All Class Variables ............ 888
- Example: Displaying Summary Statistics for All Combinations of the Class Variables ........................................ 888
- Understanding Types .......................................................... 889
- Using the TYPES Statement in PROC MEANS to Combine Class Variables ....... 891
- Example: Using the TYPES Statement in PROC MEANS ........................ 892
- Using the NWAY Option in PROC MEANS to Combine Class Variables ........... 894
- Example: Using the NWAY Option in Multiple PROC MEANS Steps .............. 894
- Using the WHERE= Option in PROC MEANS to Combine Class Variables ......... 896
- Example: Using the WHERE= Option in PROC MEANS ........................ 897
- Comparative Example: Displaying Summary Statistics for Combinations of Class Variables ............................................ 898
- Additional Features ............................................................ 900

- Summary .................................................................... 901
- Using an Index for Efficient WHERE Processing ............................ 901
- Identifying Available Indexes .............................................. 901
- Identifying Conditions That Can Be Optimized ............................. 901
- Estimating the Number of Observations .................................... 901
- Comparing Probable Resource Usage ........................................ 902
- Deciding Whether to Create an Index ...................................... 902
- Comparing Procedures That Produce Detail Reports ....................... 902
- Comparing Tools for Summarizing Data ..................................... 902

- Quiz ........................................................................ 903
