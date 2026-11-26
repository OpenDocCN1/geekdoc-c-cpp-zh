What you might instead see is a page with the columns you selected in Standard View, that is, the kind of view that we have seen before. At the bottom of that page in Standard View, there would then be the following text indicating the reasons why Datasheet View wasn't possible.

Take the following paragraph as a warning not to make Datasheet View a key part of your user experience. An Administrator can afford to spend time getting one of his PCs to work with Datasheet View; he can't afford the time to get all those different user PC configurations working.

The list is displayed in Standard view. It cannot be displayed in Datasheet view for one or more of the following reasons: A datasheet component compatible with Microsoft SharePoint Foundation is not installed, your browser does not support ActiveX controls, a component is not properly configured for 32-bit or 64-bit support, or support for ActiveX controls is disabled.

This message indicates the main possible problems, which are listed in the following bullet points:

+   - Your browser does not support ActiveX controls; it is not Internet Explorer.
+   - A component is not correctly configured; Microsoft doesn't know why it's not working.
+   - Support for ActiveX controls is disabled; it is possible that your ActiveX settings aren't quite what the application expects them to be.

The first couple of these you can't do much about. The first is a certain “No.” If you don't have Internet Explorer you can't fix it. The second is so unclear that it is impossible to trace.

That leaves the third one. You can try amending your ActiveX settings in IE for the security zone in which the SPF1 site is located. (Again, if you don't have IE you don't have ActiveX settings you can amend.)

If that doesn't work you may have been hit by the mixed Office versions problem. Datasheet View requires a particular Office application to be installed in the client. If the client is running only one 2007 or 2003 Office application in addition to a full suite of Office 2010 applications, this may have confused Datasheet View into looking for the wrong application (version) and not finding it. If it can't find it, Datasheet View won't work.

Figure 8.7 is taken from a client system running Office 2007 on XPPro where the browser is IE8. When preparing this hour, I couldn't get Datasheet View to run on a client running Office 2010 on Windows 7 despite the browser there also being