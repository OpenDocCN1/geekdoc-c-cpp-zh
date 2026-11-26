the CAS table to create. The complete way of specifying this parameter with only the name key follows:

```
In [27]: out = conn.history(casout=dict(name='hist'))
```

This is such a common idiom that the server enables you to specify dictionary values with only the first specified key given (for example, name), just using the value of that key. That is a mouthful, but it is easier than it sounds. It just means that rather than having to use the dict to create a nested dictionary, you could simply do the following:

```
In [28]: out = conn.history(casout='hist')
```

Of course, if you need to use any other keys in the casout parameter, you must use the dict form. This conversion of a scalar value to a dictionary value is common when specifying input tables and variable lists of tables, which we see later on.

Now that we have spent some time on the input side of CAS actions, let's look at the output side.

# CAS Action Results

Up to now, all of our examples have stored the result of the action calls in a variable, but we have not done anything with the results yet. Let's start by using our example of all of the CAS parameter types.

```
In [29]: out = conn.echo(
......:     boolean_true = True,
......:     boolean_false = False,
......:     double = 3.14159,
......:     int32 = 1776,
......:     int64 = 2**60,
......:     string = u'I like snowmen!
\u2603',
......:     list = [u'item1', u'item2',
......:             u'item3'],
......:     dict = {'key1': 'value1',
......:             'key2': 'value2',
......:             'key3': 3}
......: )
```

Displaying the contents of the out variable gives: