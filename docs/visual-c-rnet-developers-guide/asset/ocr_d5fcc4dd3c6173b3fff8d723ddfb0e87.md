# Performing a Test

You'll want to check the signed control for flaws. First, check the digital signature implantation. Use the PESIGMGR utility to do this. All you need to supply is the name of the file you want to check. If you get a success message, check that the digital signature object properly represents the executable code by using the CHKTRUST utility. This utility performs the same steps a user's browser will. It examines the digital signature object and then the X.509 certificates. If they both check out, CHKTRUST will also check image file code to see if it compares with the signed cryptographic digest. CHKTRUST performs one final act not usually performed by your browser. It checks the linkage between the various certificates and makes sure that the dependency chain eventually ends up at the root. Windows 2000 (and later) users can also check the certificate visually by right-clicking the file and choosing Properties. Signed files will have a Digital Signatures tab that you can view.

The last verification step is to use the control. You have to do this over an Internet or intranet connection; nothing else will do. Move the control to your Internet server, unregister it at your local machine, and then view the test page using your browser. If everything works right, you should see a certificate displayed when your browser downloads the control.

Your test can fail even with a properly signed control. First, look for an improperly formatted <OBJECT>-tag. Make sure your CODEBASE attribute points to the location of the control. In addition, use an URL instead of a directory location on your machine. For example, if your control is located in the CONTROLS subdirectory of the Web site root, use an URL like http://www.mycompany.com/CONTROLS/EXMP1.OCX with the CODEBASE attribute.

Double-check your control after signing locally as well. It's unlikely that the signing process will damage the control, but it could happen. Make sure the control works on your local test page if it doesn't work properly the first time you test it at the remote location.

# Security Standards

Security is an ongoing problem, and vendors are constantly seeking new ways to overcome problems created by crackers. One way they do this is by creating standards groups to study the problem and define new solutions. Standards groups are working even as you read this to create new methods for protecting data. Learning about the standards will save considerable time. You won't have to reinvent the wheel and create everything from scratch. In addition, your security methods will mesh with those used by other developers, reducing the user learning curve and making it possible for you to use tools developed for other programmers.

I could write an entire book on just security standards, so consider the information in the sections that follow just the tip of the iceberg. The standards that follow are those that you'll want to use most often to create applications today.

# Windows 2000 Authentication Over HTTP

Windows 2000 authentication is less a programmer issue and more a network setup issue. However, you should know about authentication issues, especially if you plan to work with intranets or Internets. Windows 2000 supports two basic types of authentication.

The first method of authentication is Windows 2000 Challenge/Response. This method relies on communication between the server and the client without any form of user input. The server asks the client to provide the username and password the user supplied during initial login to the system. The client provides a specially encrypted username and password. It