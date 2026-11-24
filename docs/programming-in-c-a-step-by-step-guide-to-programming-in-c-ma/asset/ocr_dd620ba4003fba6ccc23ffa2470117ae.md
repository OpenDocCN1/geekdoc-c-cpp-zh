```
return count;
}
float cal_avg(void)
{
/* compute average and return*/
return (float)sum/lines;
}
```

In the above program the variables sum and lines are globally declared and hence they could be used in both the functions main() and cal_avg()

# Self Assessment Questions

+   7.The variables declared in the main() function are the global variables.
+   (True/False)
+   8.The global variables are more secured than the automatic variables in
+   a program. (True/False)

# 6.5 Static Variables

Static variables are defined within individual functions and therefore have the same scope as automatic variables,
i.e. they are local to the functions in which they are declared. Unlike automatic variables, however, static variables
retain their values throughout the life of the program. As a result, if a function is exited and then reentered later, the
static variables defined within that function will retain their previous values. This feature allows functions to retain