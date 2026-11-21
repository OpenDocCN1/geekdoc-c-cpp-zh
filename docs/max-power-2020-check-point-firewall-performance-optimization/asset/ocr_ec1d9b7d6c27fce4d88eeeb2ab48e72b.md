![](bbox=[0.192, 0.102, 0.875, 0.613])

Figure 13-178: Using ksar to Graph sar Data

While not included with the Gaia operating system, **ksar** can be downloaded for free from https://sourceforge.net/projects/ksar.

If your organization already has a third-party network monitoring and graphing utility in use, sar data can be exported using the Linux **sadf** tool which is built-in to Gaia.

**sadf** can take **sar** data and output it into XML format (**-x** option) or a relational database format (**-d** option) which permits the **sar** data to be easily imported into your third-party utility for further analysis and graphing.