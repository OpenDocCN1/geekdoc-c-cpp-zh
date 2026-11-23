this is critical. Would you want to open a weather application to see what the current temperature is? So think about the information that your application provides to your users, and decide if some of the more useful data can be put into a more immediately accessible location: your tile.

# Embracing the Cloud

The cloud is significant because of the way users interact with both their applications and their data. Specifically, look at some of the demonstrations of the technology. One of the key selling points is the ubiquitous nature of the data. Start watching a video on Xbox, pause it, and then launch the video on your desktop. It remembers where you were when you paused and continues the video from that point. Create a document on your Surface tablet while on the commute home. Save the document, and then when you get home, launch your laptop, and your document is there, ready to be used. It even remembers where in the document you were.

All this functionality is made possible by using the cloud as your backing storage. Windows App interact well with Windows Azure. Make sure you take advantage of this as you consider the different storage modes and locations that your application might find useful.

# CREATING A WINDOWS APP

It is a good idea to create your Windows App using a language with which you are already familiar. Fortunately, you can write Windows Apps in most .NET languages, including Visual Basic and C#. Also, Visual Studio provides the ability to create Windows Apps using HTML and JavaScript.

That last combination is aimed at making it easy for web developers to create Windows Apps. The form of JavaScript used is syntactically the same as regular JavaScript, but it uses the Windows Runtime (WinRT) libraries to perform its tasks. This requirement has the unfortunate side effect of making Windows Apps incompatible with browsers.

There are a number of requirements that must be met in order for you to create and test a Windows app. The easiest option is to be running