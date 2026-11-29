# 3.4 XML Gotchas

There are several XML “gotchas” that you will likely experience when starting off with XQuery. Chief among these is XML namespaces. If you write a query against an XML document and end up with no results—this is called an empty sequence—then chances are good that you’ve encountered a namespace error. As Liam Quin, XML Activity Lead at the W3C, notes, “Namespace declarations can be inconvenient to remember, and errors in them are frequently the source of subtle and hard-to-diagnose errors.” But namespaces are not the only common source of error.

Another common problem arises from certain characters that you might want to use in your XQuery code but that XML and XQuery reserve; we will learn how to escape these characters. Finally, we need to say

![](bbox=[0.142, 0.45, 0.902, 0.875])

Figure 3.1: XPath 3.1 and XQuery 3.1 Type System, Items