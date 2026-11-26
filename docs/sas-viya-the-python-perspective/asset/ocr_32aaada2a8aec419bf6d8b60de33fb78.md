| numeric | variables such as the sample mean, |
| sample | variance, sample size, sum of |
| squares, and so on | |
| simple.topk | : Returns the top-K and bottom-K |
| distinct values of | each variable included in the |
| variable list based | on a user-specified ranking order |

Once an action set has been loaded, it cannot be unloaded. The overhead for keeping an action set loaded is minimal, so this issue doesn't make a significant difference.

That is really all there is to loading action sets. We still do not have data in our system, so we cannot use any of the simple statistics actions yet. Let's review some final details about options and dealing with errors in the next section, then the following chapter gets into the ways of loading data and using the analytical actions on those data sets.

# Details

We have covered the overall workings of connecting to a CAS host, running CAS actions, working with the results of CAS actions, and loading CAS action sets. However, there are some details that we haven't covered. Although these items aren't necessary for using SWAT and CAS, they can be quite useful to have in your tool belt.

# Getting Help

Even though we have already covered the methods for getting help from CAS, it is an important topic to recap. Every object in the SWAT package uses the standard Python method of surfacing documentation. This includes the help function in Python (for example, help(swat.CAS)), the ? suffix operator in IPython and Jupyter (for example, swat.CAS?), and any other tool that uses Python's docstrings.

In addition, action sets and actions that are loaded dynamically also support the same Python, IPython, and Jupyter Help system hooks (for example, conn.summary?).

Keep in mind that tab completion on the CAS objects and other objects in