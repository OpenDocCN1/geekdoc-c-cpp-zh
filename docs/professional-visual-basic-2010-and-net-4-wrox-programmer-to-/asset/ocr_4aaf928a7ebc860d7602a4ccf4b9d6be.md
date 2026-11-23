```
item.Text = definitions(i - 1)
    DefinitionMenu.Items.Add(item)
Next
End If
Catch ex As Exception
    MessageBox.Show(ex.Message, "Error getting definitions",
        MessageBoxButtons.OK, MessageBoxIcon.Error)
End Try
End Sub
```

Code snippet from DefinePad

The bulk of the code in this event is to limit the number of items displayed in the menu. The actual functional part of the routine is the call to the Define method of the GoogleClient. If you trace through the code as it runs, you'll see the WebRequest generated, the call made, and the resulting response stream parsed into the individual items as desired. Finally, you can use the returned list to create a set of menu items (that don't actually do anything), and display the "menu." Clicking on any definition closes the menu.

+   11. To test the application, run it. Type or copy some text into the text box, select a word, and right-click on it. After a brief pause, you should see the definitions for the word (Figure 29-3 shows definitions of "protocol").

![](bbox=[0.1, 0.4, 0.5, 0.63])

FIGURE 29-3

While it isn't as sexy as Web services, using this technique (WebRequest, screen scraping of the resulting HTML) can provide access to a great deal of the Internet's functionality for your applications.

# Simplifying Common Web Requests with WebClient

When I first saw a demo of WebRequest class in early 2000, I was delighted. Here was the capability to easily access Internet resources. However, one of the other attendees of the demo asked, "Why is that so difficult? You need to do so much to get it to work." The next time I saw the same WebRequest demo, the presenter concluded with, "For those of you doing the common scenarios, we have an even easier way." He then went on to show us how to use System.Net.WebClient.

For those times when you just want to send a GET or POST request and download a file or the resulting data, you can forget about WebRequest/WebResponse. WebClient abstracts away all of the little details of making Web requests, and makes it amazingly easy to grab data from the Web. It does this by abstracting out the most commonly used tasks people perform with WebRequest/WebResponse. The WebClient class includes methods for uploading and downloading data, strings, and files.