additional keyword arguments. Also, you can mix both. The only caveat is that if you mix them, you must put the positional arguments first just like with any Python function.

```
In [81]: swat.set_option('cas.dataset.index_name',
 'Variable',
 ....:
 'cas.dataset.format',
 'dataframe',
 ....:
 exception_on_severity=2,
 ....:
 print_messages=False)
```

The next function, swat.reset_option, resets options back to their default value:

```
In [82]: swat.reset_option('cas.exception_on_severity')
```

```
In [83]:
print(swat.get_option('cas.exception_on_severity'))
None
```

Note that we used the print function in the preceding code since IPython does not display a None value as a result. Nonetheless, you can see that the value of cas.exception_on_severity was set back to the default of None.

Just as with swat.describe_option, you can specify multiple names of options to reset. In addition, executing swat.reset_option with no arguments resets all of the option values back to their default values.

The final option function is swat.option_context. Again, this works just like its counterpart in Pandas. It enables you to specify option settings for a particular context in Python using the with statement. For example, if we wanted to turn on CAS action tracing for a block of code, the swat.option_context in conjunction with the Python with statement sets up an environment where the options are set at the beginning of the context and are reset back to their previous values at the end of the context. Let's see this in action using the cas.trace_actions option:

```
In [84]: swat.reset_option('trace_actions')
```

```
In [85]: swat.get_option('trace_actions')
Out[85]: False
```

```
In [86]: with swat.option_context('cas.trace_actions',
```