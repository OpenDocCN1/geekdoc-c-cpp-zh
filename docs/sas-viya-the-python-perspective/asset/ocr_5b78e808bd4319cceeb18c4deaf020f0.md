# Chapter 5: The CASAction and CASTable Objects

# Getting Started with the CASAction Objects

+   Setting Nested Parameters

+   Setting Parameters as Attributes

+   Retrieving and Removing Action Parameters

# First Steps with the CASTable Object

+   Manually Creating a CASTable Object

+   CASTable Action Interface

+   Setting CASTable Parameters

+   Managing Parameters Using the Method Interface

+   Managing Parameters Using the Attribute Interface

+   Materializing CASTable Parameters

# Conclusion

All of the CAS action calls that we have covered so far look like method calls on an object (such as conn.loadtable(...), conn.columninfo(...), and so on). However, looks can be deceiving. Python has the ability to make any object look like a function. All of these action calls are actually instances of CASAction objects that are being called.

Another commonly used object in SWAT is the CASTable object. The CASTable object is the most important object in the SWAT package besides the CAS connection object. It keeps your CAS table settings in one object. Also, it enables you to directly call CAS actions on the table object rather than always having to supply them as a parameter to the action. There are other more advanced features that we discuss in the next chapter.

Both the CASAction and CASTable objects manage parameters using the same methods, which is the reason for discussing them together here. In this chapter, we first look at creating CASAction instances manually and