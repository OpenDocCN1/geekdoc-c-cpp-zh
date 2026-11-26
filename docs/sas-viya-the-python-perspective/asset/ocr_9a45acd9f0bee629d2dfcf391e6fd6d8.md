# # Writing Your Own Data Message Handlers

Although most people are well-served with the supplied data message handler classes, you might have a custom data format or an unsupported database that you want to use for loading data into CAS. The first thing you need to decide is if using a Python-based data message handler is the appropriate choice. As mentioned in the previous section, there is a lot of overhead in transforming data into and out of Python objects as well as performance limitations of Python's looping constructs. So, if you have a large amount of data to move into CAS, you might want to consider exporting it to CSV or another common format that can be copied to the server and loaded through the loadtable action. However, if you have a reasonable amount of data for this technique and simply want a way to load custom data from Python, then writing your own data message handler could be the solution that you are looking for.

Writing a custom data message handler isn't difficult. Most of the work is already done for you in the CASDataMsgHandler class. This class does all of the low-level communication with the server and creates all of the needed data structures behind the scenes. All you need to do is create the attributes for each of the columns to be uploaded and implement a getrow method that can return a specified row of data from the underlying data store.

Here is a simple example that loads data from a hardcoded structure in the class definition:

```
class MyDMH(dmh.CASDataMsgHandler):

    def __init__(self):
        self.data = [
            ('Alfred', 'M', 14, 69, 112.5),
            ('Alice', 'F', 13, 56.5, 84),
            ('Barbara', 'F', 13, 65.3, 98),
            ('Carol', 'F', 14, 62.8, 102.5),
            ('Henry', 'M', 14, 63.5, 102.5),
        ]

vars = [
    dict(name='name', label='Name',
    type='varchar'),
    dict(name='sex', label='Sex', type='varchar'),
    dict(name='age', label='Age', type='int32'),
```