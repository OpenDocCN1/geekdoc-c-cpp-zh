
### ByGroupInfo

| Origin | Origin_f | _key_ |
|---|---|---|
| Asia | Asia | Asia |
| Europe | Europe | Europe |
| USA | USA | USA |

### ByGroup1.Summary

#### Descriptive Statistics for CARS2

| Origin | Column | Min | Max |
|---|---|---|---|
| Asia | MSRP | 10280.0 | 89765.0 |
| Asia | Invoice | 9875.0 | 79978.0 |

### ByGroup2.Summary

#### Descriptive Statistics for CARS2

| Origin | Column | Min | Max |
|---|---|---|---|
| Europe | MSRP | 16999.0 | 192465.0 |
| Europe | Invoice | 15437.0 | 173560.0 |

### ByGroup3.Topk

## Top and Bottom Distinct Values for CARS2

| Origin | Column | FmtVar | Rank |
| :--- | :--- | :--- | :--- |
| USA | MSRP | 81795 | 1 |
| USA | MSRP | 10995 | 145 |
| USA | Invoice | 74451 | 1 |
| USA | Invoice | 10319 | 147 |

## Miscellaneous Information on Distinct Values for CARS2

| Origin | Column | N | TruncatedTopk | TruncatedBtmk | ScoreOthe |
| :--- | :--- | :--- | :--- | :--- | :--- |
| USA | MSRP | 145 | 0 | 0 | NA |
| USA | Invoice | 147 | 0 | 0 | NA |

In the example above, we called the summary action and the topk action on two different sessions. The getnext function returns each CASResponse and the associated connection object at each iteration until all of the responses from all connections have been processed. In this case, the actions ran fast enough that the results still displayed in the order in which we executed them. However, for longer running actions, the output may be interleaved. You can use the returned CAS connection object to keep track of which connection the responses and results belong to.

Just as with the callback scenario, you can get an ‘action-restart’ event in the updateflags of the response object here as well. If necessary, your code should check this flag and act accordingly.

With these three different ways of processing results from CAS, you have options to cover the gamut from simple action calls that return all the combined results all the way up to processing results from multiple connections at once.

## Connecting to Existing Sessions

While you can only run one action in a session at a time, it is possible to connect to existing sessions multiple times. This can be handy if you ran some actions while at work and want to continue your work from home when they are finished. Connecting to an existing session is fairly easy, you just need to know the session ID. While you could write down the session ID and take that with you, there is an easier way. Each Python connection is tagged with a more user-friendly name. You can see it when you display the string representation of a CAS connection object.

```
In [12]: conn
Out[12]: CAS('server-name.mycompany.com', 5570,
             'username', protocol='cas',
             name='py-session-1',
             session='c4bbd504-d4a7-134f-af62-9340b3dc8048')
```

This name is going to be much easier to remember than the full session ID. When you want to connect to that session from another location, you can use the listsessions action to display all of the current sessions in the server. This will list all of the sessions on the server created by you.

```
In [13]: conn.listsessions()
Out[13]:
[Session]
SessionName \
0 py-session-1:Mon Oct 31 16:29:34 2016
1 py-session-88:Mon Oct 31 16:34:20 2016
UUID State \
0 c4bbd504-d4a7-134f-af62-9340b3dc8048 Connected
1 45b6ce2f-610f-e847-af87-78ee9a8523b9 Connected
Authentication Userid
0 Active Directory username
1 Active Directory username
+ Elapsed: 0.000429s, mem: 0.0904mb
```

We can now get the full session ID by looking for the user-friendly name in the SessionName column and copying the corresponding UUID value. Now that we have that, we can specify the UUID in the session parameter of a new connection.

```
In [14]: conn2 = swat.CAS('server-name.mycompany.com',
5570,
    session='c4bbd504-d4a7-134f-af62-9340b3dc8048')
```

Your new connection is now connected to the specified session. Also, since the sessions are language agnostic, you can connect to existing CAS sessions created from other language interfaces such as Java or SAS.

## Communicating Securely

If your server is configured to use TLS encryption either through the binary interface or using the REST interface through HTTPS, you will need to set the path to the file that contains the certificate chain to verify your connections. See SAS' documentation on the different methods for creating your certificate files for use with CAS. Configuring the client is done by setting a CAS_CLIENT_SSL_CA_LIST environment variable. The method for setting environment variables varies by platform (or even command shell on Linux). Below is the way to set the environment variable using the bash shell on Linux.

```
export CAS_CLIENT_SSL_CA_LIST='/path/to/cacerts/trustedcerts.pem'
```

With this variable set, you should now be able to connect to your CAS server securely.

## Conclusion

With the information in this chapter, you should be able to make educated decisions on which interface (binary or REST) you want to use. You can take advantage of multiple different styles of response handling depending on your needs. You can also connect to existing sessions, and connect to CAS using encrypted communications. This knowledge should allow you to handle more advanced uses of CAS connections and workflows.

## Appendix A: A Crash Course in Python

- IPython and Jupyter
- Data Types and Collections
  - Numeric Data Types
  - Character Data Types
  - Booleans
  - Lists and Tuples
  - Other Types
- Flow Control
  - Conditional Code
  - Looping
- Functions
- Classes and Objects
- Exceptions
- Context Managers
- Using the Pandas Package
  - Data Structures
  - Data Selection
- Creating Plots and Charts
  - Plotting from Pandas DataFrame Methods
  - Plotting DataFrames using Plotly and Cufflinks
  - Creating Graphics with Matplotlib
  - Interactive Visualization with Bokeh
- Conclusion

We expect that you have some familiarity with Python or you have at least some programming experience. We do not attempt to teach you everything about Python because there are many good books already out there for that purpose. However, we do want to briefly cover the major features that are necessary to take full advantage of the packages that are covered in this book.

## IPython and Jupyter

Our first topic is which environment you would like to work in. With Python, you have many choices. You can use the standard Python interactive interpreter, which is quite nice compared to many other scripting language interpreters, but there are other choices that you might find even better.

A step up from the standard Python interpreter is the IPython interpreter. It starts from a command line just like the normal Python interpreter, but it includes some nice features that enhance interactive use. Features include tab completion of methods and attributes on objects, easy access to documentation strings, automatic display of results, and input and output history. Here is a brief demonstration of the ipython shell.

```
% ipython
Python 3.4.1 (default, Jun 3 2014, 16:31:42)
Type "copyright", "credits" or "license" for more
information.

IPython 3.0.0 -- An enhanced Interactive Python.
?       -> Introduction and overview of IPython's
features.
%quickref -> Quick reference.
help    -> Python's own help system.
object? -> Details about 'object', use 'object??' for
extra details.

In [1]: a = 'hello'

In [2]: b = 'world'

In [3]: a + ' ' + b
Out[3]: 'hello world'

In [4]: Out[3]
Out[4]: 'hello world'

In [5]: In[3]
Out[5]: 'hello world'

In [6]: a
Out[6]: 'hello'
```

IPython also has a web-based notebook interface called Jupyter, which was previously known as IPython notebook. This notebook includes the same behaviors as the IPython shell, but with an attractive web interface. The web interface enables Python objects to be displayed graphically inline with the code. In addition, you can document your code in the notebook as well with formatted text, equations, and so on. Notebooks can be saved in their own format for use later or for sharing with others, or they can be exported to formats such as HTML for publishing on the web. You can start the notebook interface with the command jupyter notebook, or you can start it on Windows from the Anaconda menu.

![](img/69849ce92238e837aae657650debea64_371_0.png)

In addition to IPython and Jupyter, there are more formal integrated development environments such as Spyder, Canopy, and Wing that include
