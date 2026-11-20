
## Creating Topic Files

At this point, we are ready to create our topic files. These are the files your user can view for help on topics listed in the contents region of the help system. We will have eight such files in our example (one for each of the two headings and one for each of the two sets of three topics).

Each file is individually created and saved as an HTML file. To create the first file (for Heading 1), choose New under the File menu. Select HTML File and click OK. Enter a name for the file (Heading 1) and click OK. A topic file HTML framework will appear:

![](img/da3db8c23c9184c7b36b2733f0aad18a_1162_0.png)

The window on the right is where you type your topic information. The file has some HTML code there already. If you've never seen HTML before, don't panic. We will make it easy. We are only concerned with what goes between the <BODY> and </BODY> 'tags'. These tags mark the beginning and end of the text displayed when a user selects this particular heading topic.

Most HTML tags work in pairs. The first tag says start something, then the second tag with the slash preface </> says stop something. Hence, <BODY> says the body of the text starts here. The </BODY> tag says the body stops here. It's really pretty easy to understand HTML.

It would help to know just a little more HTML to make your text have a nice appearance. To change the font, use the FONT tag: <FONT FACE="FontName" SIZE="FontSize"> where FontName is the name of the desired font and FontSize the desired size. Notice this is very similar to the Font constructor in Visual C#. When you are done with one font and want to specify a new one, you must use a </FONT> tag before specifying the new font. To bold text, use the <STRONG> and </STRONG> tags. To delineate a paragraph in HTML, use the <P> and </P> tags. To cause a line break, use <BR>. There is no corresponding </BR> tag.

So, using our minimal HTML knowledge (if you know more, use it), we can create our first topic file. The HTML I used to create the first topic (Heading1) is: <BODY>

```
<STRONG>
This is Heading 1
</STRONG>
<P>
This is where I explain what the subtopics available under this heading are.
</P>
</BODY>
```

This HTML will create this finished topic:

### This is Heading 1

This is where I explain what the subtopics available under this heading are.

When done typing this first topic, choose **Close File** under the **File** menu. Select a file name (I used **Heading1.HTM**) to use and save the topic file. Of course, at any time, you can reopen, modify and resave any topic file.

You repeat the above process for every topic in your help system. That is, create a new file, type your topic and save it. You will have an HTM file for every topic in your help system. For our example, create seven more HTM files using whatever text and formatting you desire. The files I created are saved as: **Heading1.HTM, Topic21.HTM, Topic11.HTM, Topic12.HTM, Topic13.HTM, Heading2.HTM, Topic21.HTM, Topic22.HTM, Topic23.HTM.**

Creating HTML topic files using the Help Workshop is a bit tedious. You need to use HTML tags and don't really know what your topic file will look like until you've completed the help system. Using a **WYSIWYG** (what you see is what you get) editor is a better choice. Such editors allow you to create HTML files without knowing any HTML. You just type the file in a normal word processing-type environment, then save it in HTML format. There are several WYSIWYG HTML editors available. Microsoft **FrontPage** is an excellent web page editor. Check Internet download sites for other options. Also, most word processors offer an option to save a document as an HTML file. I always use a WYSIWYG editor (FrontPage is my choice) for topic files. I simply save each topic file in the same folder as my help system files, just as if I was using the built-in editor.

Next, we create a **Table of Contents** file. But, before leaving your topic files, make sure they are as complete and accurate as possible. And, again, please check for misspellings – nothing scares a user more than a poorly prepared help file. They quickly draw the conclusion that if the help system is not built with care, the application must also be sloppily built.

## Creating Table of Contents File

The Table of Contents file specifies the hierarchy of topics to display when the help system's Contents tab is selected. In the HTML Help Workshop, choose the New option under the File menu. Choose Table of Contents, then click OK. The following window appears:

![](img/da3db8c23c9184c7b36b2733f0aad18a_1166_0.png)

We want to add two headings with three topics under each. To insert a heading, in the right frame, click the toolbar button with a folder (Insert a heading). This window appears:

![](img/da3db8c23c9184c7b36b2733f0aad18a_1166_1.png)

Type a title for the entry in Entry title (this is what will appear in the Contents – I used My First Heading).

You also need to link this topic to its topic file (HTM file). To do this, click Add and this appears:

![](img/da3db8c23c9184c7b36b2733f0aad18a_1167_0.png)

Click the Browse button and 'point' to the corresponding topic file (Heading1.HTM in this case). Click OK to close this window.

Click OK to close the Table of Contents entry window and you'll now see:

![](img/da3db8c23c9184c7b36b2733f0aad18a_1167_1.png)

You've created your first entry in the Table of Contents. Notice the icon next to the heading is an 'open folder.' To change this to the more familiar 'open book,' click the top toolbar button (Contents properties). In the window that appears, remove the check mark next to 'Use Folders Instead of Books,' and click OK.

Now, we need to enter our first topic under this first heading. Click the toolbar button (Insert a page) under the heading button. This dialog will appear:

![](img/da3db8c23c9184c7b36b2733f0aad18a_1168_0.png)

Answer No – we want the entry after the heading topic. At this point, you follow the same steps followed for the heading: enter a title and add a link to the topic file.

Add Table of Contents entries for all topic files in our little example. Use whatever titling information you choose. When you enter the second heading, it will be listed under the third topic in the first heading. To move it to the left (making it a major heading), right-click the heading and choose Move Left, the left arrow button on the toolbar). When done, I have this:

![](img/da3db8c23c9184c7b36b2733f0aad18a_1168_1.png)

Save the contents file. Choose **Close File** under the **File** menu and assign a name of **Sample.HHC** to this contents file.

## Compiling the Help File

We're almost ready to compile and create our help system. Before doing this, we need to add entries to the Project file. The project file at this point appears as:

![](img/da3db8c23c9184c7b36b2733f0aad18a_1171_0.png)

We first need to add our topic files. To do this, choose the Add/remove topic files toolbar button. In the window that appears, click Add, then select all topics files. You should see:

![](img/da3db8c23c9184c7b36b2733f0aad18a_1171_1.png)

Click OK.

Now, the project file has the topic files added:

![](img/da3db8c23c9184c7b36b2733f0aad18a_1172_0.png)

Now, we specify the Table of Contents file and set a few other properties. Click the Change project options toolbar button. Click the General tab and type a title for your help system (I used My Sample Help File) and specify the default file (Heading1.htm):

![](img/da3db8c23c9184c7b36b2733f0aad18a_1172_1.png)

Click on the Files tab and select Sample.hhc as your contents file. Click OK to complete specification of your project file. At this point, save all files by choosing Save Project under the File menu.

We can now compile our project into the finished product – a complete HTML help system. To do this, click the Compile HTML file button (resembles a meat grinder) on the workshop toolbar. Browse so your project file (Sample.hhp) is selected. Choose Compile in the resulting window and things start ‘grinding.’ If no errors are reported, you should now have a CHM file in your directory. If errors did occur, you need to fix any reported problems.
