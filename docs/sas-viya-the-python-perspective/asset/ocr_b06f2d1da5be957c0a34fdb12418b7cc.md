# # Dropping a Caslib

If you want to remove a caslib, it’s as simple as using the dropcaslib action.

```
In [93]: conn.dropcaslib('research')
NOTE: 'CASUSER(username)' is now the active caslib.
NOTE: Cloud Analytic Services removed the caslib
'research'.
Out[93]: + Elapsed: 0.000631s, sys: 0.001s, mem: 0.0682mb
```

Notice that if you drop a caslib that was the active caslib, the active flag gets set on the previously active caslib. Also, if you drop a global caslib, multiple users might be affected.

# ## Conclusion

We have covered a lot of ground in this chapter about getting your data into CAS. We started with learning what caslibs and CAS tables are. We then used the loadtable action to load data files that are stored on the server. From the client side, we used the upload method on the CAS connection object to upload local files, URLs, and Pandas DataFrames. The next step was to load data from various sources using data message handlers. Finally, we wrote our own custom data message handlers.

We also went through the process of creating and dropping a caslib so that you can create your own.

With all of these techniques, you now have the ability to get data into CAS in various ways and to organize it. In the next chapter, we describe the CASAction and CASable objects.

+   1 Support for data types might vary depending on your version of CAS.
+   2 US Department of Agriculture. “Crop Year 2014 Disaster Declarations.” US Department of Agriculture Data Catalog. Available
+   http://www.fsa.usda.gov/Internet/FSA_File/disaster_cty_list_ytd_14.xls. Accessed December 6, 2016.