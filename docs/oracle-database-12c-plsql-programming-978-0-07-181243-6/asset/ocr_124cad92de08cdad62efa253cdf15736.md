```
18 , NULL
19 , NULL
20 , TRUE);
21
22 /* Print messages for not found and found. */
23 IF lv_difference THEN
24 dbms_output.put_line('None found.');
25 ELSE
26 dbms_output.put_line('Difference found.');
27 END IF;
28 END;
29 /
```

Line 3 declares a local variable using a package data type. Lines 7 through 12 call the create_comparison procedure of the dbms_comparison package. You must ensure that the comparison_name parameter is unique. A second attempt with the same name will fail because the names will conflict in the table where Oracle stores it. You also should observe that different table names are assigned to the object_name and remote_object_name parameters. The call to the compare function of the dbms_comparison package on lines 16 through 20 returns a Boolean value to the lv_difference variable on line 15. If you forgot that the comparison_name parameter must be unique, this error message will remind you of it:

![](bbox=[0.05, 0.47, 0.85, 0.56])

You can use the purge_comparison or drop_comparison procedures to remove prior comparison data, like this:

![](bbox=[0.05, 0.61, 0.6, 0.7])

The following query returns some of the stored metadata that describes any comparison differences detected between the member#1 and member#2 tables:

![](bbox=[0.05, 0.75, 0.8, 0.88])