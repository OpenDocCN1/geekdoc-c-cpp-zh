# # 12 User Interfaces

+   - Learn how to place buttons that run macros on the Excel worksheet
+   - Develop more knowledge on the use of message boxes
+   - Expand your ability to use input boxes
+   - Understand what event handlers are and how they relate to userforms
+   - Learn how to design and implement userforms for an Excel/VBA application
+   - See how Excel can be linked to other software applications via VBA

There is frequent interest, especially in the professional setting, to create user interfaces for Excel spreadsheets and VBA code that encapsulate an application. This is especially pertinent when the applications are being prepared for other users within the organization that may not have significant skill and knowledge of Excel. It can also lead to the development of applications that are marketed. The latter often requires the design of new elements of the Ribbon, including tabs, groups, and commands. This is a detailed software development activity that we do not explore in this book.

In Chapter 9, we created useful macros and linked them to keystroke sequences involving the Ctrl key. These were primarily to streamline formatting of the spreadsheet. Another use for macros is to initiate VBA code that involves calculations and the spreadsheet. When preparing spreadsheets for others to use, it is convenient to place a labeled button on the spreadsheet that runs the macro. We will illustrate that here.

You have seen elementary use of message boxes and input boxes in previous chapters. In this chapter, we will add some detail that allows you to customize these boxes and use them more creatively in an application. The topic of userforms is a big one when it comes to user interfaces, and we will spend considerable time and effort to introduce you to these powerful tools. Since userforms contain objects, such as buttons, which allow for user action, the VBA code that responds to these actions are called event handlers. We will introduce them.

The ability to link Excel to other software packages is varied. This often requires installing an add-in to Excel that modifies the Ribbon. It is also possible to communicate with certain packages via VBA. We will illustrate this with the MATLAB® package and Aspentech’s Hysys simulator.