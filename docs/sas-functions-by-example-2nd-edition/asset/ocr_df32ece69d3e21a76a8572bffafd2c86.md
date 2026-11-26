name is the name of the variable that will hold the variable name. You should set the length of this variable with a LENGTH statement prior to calling the routine. If the value of name is blank or the routine is being called for the first time in the DATA step, name will be replaced by the name of the first variable in the SAS data set. On subsequent calls, name is given the name of each variable in the order they are in the SAS data set. After all the names have been returned, VNEXT will return a blank value to name.

type is an optional argument. If included, it is the name of the variable that will hold the variable type ('C' = character, 'N' = numeric). Set the length of this variable to 1 before calling the routine.

length is an optional argument. If you include it, you must also supply a variable name to hold the type value. This variable will be a numeric variable and will be the storage length for the variable.

# Examples

The variables in these examples are taken from Program 15.1.

| Function | Name | Type | Length |
| :--- | :--- | :--- | :--- |
| CALL VNEXT (NAME, TYPE, LENGTH) 1st call | X | N | 8 |
| CALL VNEXT (NAME, TYPE, LENGTH) 2nd call | CHAR | C | 1 |

# Program 15.6: Determining the name, type, and length of all variables in a SAS data set

```
***Primary function: CALL VNEXT;

data var_info;
   if 0 then set var;
   length Var_name $ 32 Var_type $ 1;
   do until (missing(Var_name));
      call vnext(Var_name,Var_type,Var_length);
      if not missing(Var_name) then output;
   end;
   keep Var_;
run;

title "Listing of Data Set VAR_INFO";
proc print data=var_info noobs;
run;
```