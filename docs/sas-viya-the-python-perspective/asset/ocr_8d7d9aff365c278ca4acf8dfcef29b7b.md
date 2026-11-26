In the previous section, we used the set_params method to set top-level and nested action parameters. Using the dot-separated syntax from that section, and applying that parameter name directly to the params attribute of the action instance, we can obtain the same effect.

```
```python
In [22]: fa = conn.Fetch()
```
```

```
```python
In [23]: fa.params.table.name = 'data.iris'
```
```

```
```python
In [24]: fa.params.table.caslib = 'casuser'
```
```

```
```python
In [25]: fa
Out[25]: ?.table.Fetch(table=dict(caslib='casuser',
                                   name='data.iris'))
```
```

Unfortunately, this won't work with the list syntax of the sortby parameter because Python won't accept a number as an attribute name. However, you can specify list indexes using bracket notation.

```
```python
In [26]: fa.params.sortby[0].name = 'petal_width'
```
```

```
```python
In [27]: fa.params.sortby[0].formatted = 'raw'
```
```

```
```python
In [28]: fa.params.sortby[1].name = 'petal_length'
```
```

```
```python
In [29]: fa.params.sortby[1].formatted = 'raw'
```
```

```
```python
In [30]: fa
Out[30]: ?.table.Fetch(sortby=[dict(formatted='raw',
                                     name='petal_width'),
                                dict(formatted='raw',
                                     name='petal_width')],
                         table=dict(caslib='casuser',
                                    name='data.iris'))
```
```

To avoid entering “fa.params.sortby” repeatedly, you can store the sortby parameter in a variable and act on it separately. Since the variable contains a reference to the underlying parameter structure, it embeds the parameters in the action instance.

```
```python
In [31]: sortby = fa.params.table.sortby
```
```

```
```python
In [32]: sortby[0].name = 'petal_length'
```
```