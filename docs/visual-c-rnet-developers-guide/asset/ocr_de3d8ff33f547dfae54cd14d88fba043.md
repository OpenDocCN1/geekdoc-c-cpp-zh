```
void CDispStrExtension::DisplayStr(CHttpServerContext* pCtxt, LPTSTR
pszString)
{
// Start sending information to the new Web page including a
default title.
StartContent(pCtxt);
WriteTitle(pCtxt);

// Display the body of the new page.
*pCtxt << _T("<H3>CENTER>ISAPI Server Extension
Example</CENTER></H3><P><P>");
*pCtxt << _T("This was the string you entered:<P><EM>");
*pCtxt << _T(pszString);
*pCtxt << _T("</EM>");

// End the display area.
EndContent(pCtxt);
}
```

The function itself is easy to figure out. The first thing we do is tell Visual C++ to start a Web page. That's like adding the <HTML> and <HEAD> tags to a document. The second thing we do is output a title—just as if we were typing the <TITLE> tag into a document. The only way to override the default title is to override the WriteTitle() function—something that you can do if you'd like. Now that we've got a heading, it's time to create some body content. We have to use the stream operator to send the information. Notice that you can use any valid tags in this example, or even add client side script if desired. Anything you can do with a standard HTML document, you can do with your ISAPI extension. We'll see in just a few moments how all these tags work together to produce a Web page. You'll also want to notice that we send the string we got from the Web page back to the new Web page—you don't even have to convert the values to text to make them work. The final function call we use, EndContent(), tells Visual C++ that we're done sending information. It's like adding the </HTML> to the end of the document.

At this point, you can compile the ISAPI extension we've created. Once you successfully compile it, move the DLL to your Web server. There are several logical places to put the DLL, but the two most common would be a Scripts directory or a special Controls directory. I normally keep all my controls in one place in a Controls directory to make them easy to locate, but the actual location you use isn't that important. The only criteria are that the user be able to access the directory containing the DLL through your Web site and that you've marked the directory as executable using the Internet service manager provided with your Web server.

# Running the Test Application

The test application for this example is a simple Web page. You'll find it in the \Chapter 11 directory of the source code CD as Extend.HTM. This Web page assumes that you've