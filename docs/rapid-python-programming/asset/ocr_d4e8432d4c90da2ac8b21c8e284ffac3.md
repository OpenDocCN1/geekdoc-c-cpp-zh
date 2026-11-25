# ## 3.3.3 from import

You can use both options 'from import' but note that it can make your code difficult to read. For example 'from sys import argv' and you could use 'argv' rather than 'sys.argv'. You can import all names in sys such as 'sys.exit, sys.path' in one shot like: '**import sys *'. This could also make executables larger if compiled on windows. If you are following a coding style like "PEP 8", you will need to be specific and import only the modules you plan to use.

# ## 3.3.4 Testing a Module

Since all modules are objects, you can (and should) test them as you write. Make sure you use two underscores with no spaces between the underscores. For example: **Pay ATTENTION to indentation!**

```
```python
# amodtest.py
if __name__ == '__main__':
    print 'access directly'
else:
    print 'from import'
```
```

Now run 'python ./amodtest.py[1]'.

output:
access directly

Run interactive prompt and confirm you are in same directory as 'amodtest.py'.

```
```
>>> import amodtest
from import
>>>
```
```

As you can see when the file is imported, the 'else' statement prints since it is not loaded directly. A more practical method would be:

```
```python
# fmodtest.py
def square(x):
    return x*x
if __name__ == '__main__':
    print "testing square(4) directly", square(4)
```
```

If you run it directly, it should print out 16. Next, let's build another file and import it as follows: