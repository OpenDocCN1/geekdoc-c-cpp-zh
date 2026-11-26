Once again, please remember that with SAS 9.2, CALL SORTN will sort values in a list of variables. This program was left in as a demonstration of the ORDINAL function and a simple macro.

The sort macro presented in the following program will sort the values for a set of variables and return the sorted values to the original variable names. For example, if your original variables were X1-X10, the same ten variables would have the values in sorted order after the macro was run. Here is the program:

# Program 7.13: Macro to sort values within an observation

```
***Primary function: ORDINAL;
*NOTE: CALL SORTN can be used to sort values within and observation.
This program is included to provide another example of the ORDINAL
function as well as temporary arrays;
/* Data set name */
%macro sort_array(Dsn=,
                  Base=,
                  /* Prefix of variable name
                     eg. if variables are Ques1-Ques10,
                     Base would be Ques
                  */
                  N_of_elements = /* Number of variables */
                 );
data &Dsn;
   set &Dsn;
   array &Base{&n_of_elements};
   array Temp{&n_of_elements} temporary_;
   /* Transfer values to temporary array;
   do i = 1 to &N_of_elements;
      Temp[i] = ordinal(i, of &Base.1 - &Base&N_of_elements);
   end;
   ***put them back in the original variable names in order;
   do i = 1 to &N_of_elements;
      &Base[i] = Temp[i];
   end;
   drop i;
run;
%mend sort_array;
```

# Explanation

This program uses a temporary array as a place to hold the sorted values so that they can be placed back into the original variable names. You could easily modify this program if you want to preserve the original variables and create a new series of variables to hold the sorted values. The following code shows the data set before the macro is called, the macro call, and a listing of the data set after the sorting has been done.