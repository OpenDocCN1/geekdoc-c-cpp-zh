
...:     print(err.message)
...:
ERROR: Action 'nonexistent' was not found.
ERROR: The action stopped due to errors.
The specified action was not found.

In addition to CAS action errors, there are other types of errors that you might run into while working with CAS. Let's look at how to resolve CAS action parameter problems in the next section. But first, let's reset the exception option back to the default value.

```
In [64]:
swat.options.reset_option('cas.exception_on_severity')
```

## Resolving CAS Action Parameter Problems

CAS action parameter problems can come in many forms: invalid parameter names, invalid parameter values, incorrect nesting of parameter lists, and so on. It can sometimes be difficult to immediately identify the problem. We provide you with some tips in this section that hopefully simplify your correction of CAS action parameter errors.

Let's start with an action call that creates a parameter error. We haven't covered the actions being used in this example, but you don't need to know what they do in order to see what the error is and how to fix it.

```
In [65]: out = conn.summary(table=dict(name='test',
...:     groupby=['var1',
'var2', 3]))
ERROR: An attempt was made to convert parameter
'table.groupby[2]' from int64 to parameter list, but the
conversion failed.
ERROR: The action stopped due to errors.
```

In the preceding action call, we see that we get an error concerning table.groupby[2]. When you start building parameter structures that are deeply nested, it can be difficult to see exactly what element the message refers to. One of the best tools to track down the error is the cas.trace_actions option. We haven't reached the section on setting SWAT options, but you can simply submit the following code in order to enable this option:

```
In [66]: swat.set_option('cas.trace_actions', True)
```

With this option enabled, we see all of the actions and action parameters printed out in a form that matches the error message from the server. Let's run the summary action from In [65] again.

```
In [67]: out = conn.summary(table=dict(name='test',
   ...:
       groupby=['var1',
       'var2', 3]))
[simple.summary]
  table.groupby[0] = "var1" (string)
  table.groupby[1] = "var2" (string)
  table.groupby[2] = 3 (int64)
  table.name = "test" (string)
```

ERROR: An attempt was made to convert parameter 'table.groupby[2]' from int64 to parameter list, but the conversion failed. ERROR: The action stopped due to errors.

This time we can see from the printed output that table.groupby[2] is the value 3. According to the definition of the summary action, those values must be strings, so that is the source of the error. We can now go into our action call and change the 3 to the proper value.

If you still do not see the problem, it might be a good idea to separate the parameter construction from the action call as we saw in the section on specifying action parameters. Let's build the action parameters, one at a time, including the erroneous value.

```
In [68]: params = swat.vl()
In [69]: params.table.name = 'test'
In [70]: params.table.groupby[0] = 'var1'
In [71]: params.table.groupby[1] = 'var2'
In [72]: params.table.groupby[2] = 3
In [73]: out = conn.summary(**params)
[simple.summary]
  table.groupby[0] = "var1" (string)
  table.groupby[1] = "var2" (string)
  table.groupby[2] = 3 (int64)
  table.name = "test" (string)
```

ERROR: An attempt was made to convert parameter
'table.groupby[2]' from int64 to parameter list, but the
conversion failed.
ERROR: The action stopped due to errors.

Of course, in this case the error is pretty obvious since we entered it in a line by itself. But you have parameters that are built in programmatic ways that might not be so obvious. Now our parameters are held in an object that has a syntax that maps perfectly to the output that is created by the cas.trace_actions option as well as the error message from the server. When we see this error message, we can simply display it directly from the params variable to see what the problem is and correct it.

```
In [74]: params.table.groupby[2]
Out[74]: 3
```

```
In [75]: params.table.groupby[2] = 'var3'
```

Now let's move on to the remaining class of errors.

## Handling Other Errors

All of the other errors that you encounter in SWAT are raised as swat.SWATErrors. Reasons for these errors include the inability to connect to the CAS host, out-of-memory errors, and any other errors that can occur in a networking environment. These can all be handled in the standard Python way of using try/except blocks in your code to capture them.

## SWAT Options

As we have seen more than once in this chapter, the cas.exception_on_severity option is one way of changing the behavior of the SWAT package. But there are many others. The options system in SWAT is modeled after the options system in the Pandas package. Most of the function names and behaviors are the same between the two. The primary functions that are used to get, to set, and to query options are shown in the following table.

| Function Name | Description |
|---|---|
| describe_option | Prints the description of one or more options. |
| get_option | Gets the current value of an option. |
| set_option | Sets the value of one or more options. |
| reset_option | Resets the value of one or more options back to the default. |
| option_context | Creates a context_manager that enables you to set option temporarily in a particular context. |

The first thing you might want to do is run the swat.describe_option with no arguments. This prints out a description of all of the available options. Printing the description of all options can be rather lengthy. Only a portion is displayed here:

```
In [76]: swat.describe_option()
cas.dataset.auto_castable : boolean
    Should a column of CASTable objects be automatically
    created if a CASLib and CAS table name are columns in
    the data?
    NOTE: This applies to all except the 'tuples' format.
    [default: True] [currently: True]

cas.dataset.bygroup_as_index : boolean
    If True, any by group columns are set as the DataFrame
    index.
    [default: True] [currently: True]

cas.dataset.bygroup_collision_suffix : string
    Suffix to use on the By group column name when a By
    group column
    is also included as a data column.
    [default: _by] [currently: _by]

... truncated ...
```

As you can see, the option information is formatted very much like options in Pandas. The description includes the full name of the option, the expected values or data type, a short description of the option, the default value, and the current value.

Since we have already used the cas.exception_on_severity option, let's look at its description using describe_option, as follows:

```
In [77]: swat.describe_option('cas.exception_on_severity')
cas.exception_on_severity : int or None
    Indicates the CAS action severity level at which an
exception
should be raised. None means that no exception should
be raised.
1 would raise exceptions on warnings. 2 would raise
exceptions
on errors.
[default: None] [currently: None]
```

As you can see from the description, by default, this option is set to None, which means that exceptions are never thrown. The current value is 2, for exceptions on errors. We can also get the current value of the option by using swat.get_option as follows:

```
In [78]:
print(swat.get_option('cas.exception_on_severity'))
Out[78]: None
```

Setting options is done using the swat.set_option function. This function accepts parameters in multiple forms. The most explicit way to set an option is to pass in the name of the option as a string followed by the value of the option in the next argument. We have seen this already when we set the cas.exception_on_severity option.

```
In [79]: swat.set_option('cas.exception_on_severity', 2)
```

Another form of setting options works only if the last segment of the option name (for example, exception_on_severity for cas.exception_on_severity) is unique among all of the options. If so, then you can use that name as a keyword argument to swat.set_option. The following code is equivalent to the last example:

```
In [80]: swat.set_option(exception_on_severity=2)
```

In either of the forms, it is possible to set multiple options with one call to swat.set_option. In the first form, you simply continue to add option names and values as consecutive arguments. In the second form, you add
