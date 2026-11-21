# Chapter 22. Developing Office Business Applications

+   **In This Chapter**
+   - An Overview of Office Extension Features
+   - Creating an Office Add-In
+   - Creating an Office Document Extension
+   - Extending Office with Webpages

Microsoft Office is the well-known, best-selling suite of information worker productivity applications. We are all familiar with the word processing, spreadsheet, email, and form features provided by Microsoft Word, Microsoft Excel, Microsoft Outlook, and Microsoft InfoPath. But these applications are capable of more than just their stock features. They are a development platform unto themselves, a platform that can be extended and customized to build out line-of-business applications that leverage and build on the best-of-breed features offered by each application.

For instance, a purchase-order application could leverage the end user’s familiarity with Microsoft Word to allow for data entry using a Word form, and reports and charts can be generated against purchase-order history using Excel.

In the past, the primary tool for extending Microsoft Office applications has been Visual Basic for Applications (VBA). With VBA, developers and even end users could create a broad range of solutions from simple macros to more complicated features that implement business logic and access data stored in a database. VBA offers a simple “on ramp” for accessing the object models exposed by every application in the extended suite of Microsoft Office: Project, Word, Outlook, InfoPath, PowerPoint, Publisher, and so on.

But starting with the first release of the Visual Studio Tools for Office (VSTO), Microsoft gave developers a robust way to create Office solutions in managed code (Visual Basic and Visual C#) from directly within Visual Studio.

Visual Studio 2010 was released with the fourth generation of VSTO, and it enabled you to target both Microsoft Office 2007 and Microsoft Office 2010 applications. Visual Studio 2015 has continued its support for Office application development. “VSTO” is now referred to simply as Office Developer Tools for Visual Studio. The topic of using Visual Studio for Office development is a large one that has entire books devoted to it; in this chapter, we hope to simply introduce the concepts involved with Office development and show how the Visual Studio Office project types can be used to quickly create powerful applications that leverage the existing power of Word, Excel, and Outlook. Subjects we cover include these:

+   - Creating custom actions panes
+   - Creating custom task panes
+   - Customizing the Office ribbon

We specifically do not attempt to cover the object automation models for any