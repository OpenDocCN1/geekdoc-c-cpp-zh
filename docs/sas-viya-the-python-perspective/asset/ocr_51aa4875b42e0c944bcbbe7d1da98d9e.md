session can have one or more caslibs, with each connected to a different data source. The caslibs and tables within the caslibs might have session scope or global scope depending on the options that they were created with. These details are covered in the following sections.

# Getting Started with Caslibs and CAS Tables

Since all data that is accessed by CAS must be in a caslib, it makes sense to start there when discussing how to get your data into CAS. Depending on your CAS server setup, you might already have one or more caslibs configured and ready to use. To find out what caslibs are available, use the caslibinfo action.

```
In [1]: import swat

In [2]: conn = swat.CAS('server-name.mycompany.com', 5570,
    ...:     'username', 'password')

In [3]: conn.caslibinfo()
Out[3]:
[CASLibInfo]
```

| Name | Type | Description |
| --- | --- | --- |
| CASUSER(username) | PATH | Personal File System Caslib |
| Formats | PATH | Format Caslib |

| Definition | Subdirs | Local | Active |
| --- | --- | --- | --- |
| 0 | /u/username/ | 1.0 | 0.0 | 1.0 |
| 1 | /bigdisk/lax/formats/ | 1.0 | 0.0 | 0.0 |

| Personal | Hidden |
| --- | --- |
| 0 | 1.0 | 0.0 |
| 1 | 0.0 | 0.0 |

+ Elapsed: 0.000434s, mem: 0.0971mb

We can see from this that we have two caslibs defined already. The first caslib points to our home directory. The second caslib is for holding user-defined data formats. Both of these initial caslibs are set up by a system administrator. Depending on your permissions, you might be able to add others as needed. You see that the table describing the caslibs also