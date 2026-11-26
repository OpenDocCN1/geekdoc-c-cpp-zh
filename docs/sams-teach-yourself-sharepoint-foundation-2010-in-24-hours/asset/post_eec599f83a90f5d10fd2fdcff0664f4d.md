
> **Watch Out!**
> The Upload Multiple Pictures option offers a quick way to upload numerous images from a single directory. If you require the images to be itemized, however, the total time needed might be more than that required for single uploads.

You can upload documents to a library in other ways (as discussed in the document library coverage). Even so, only the browser-based, single-upload method means that metadata entry is possible as you upload to the library.

## Creating a Document Library

A document library stores documents in the same way as a picture library stores images. Document libraries are more widely used than picture libraries, so throughout the rest of this book we concentrate almost entirely on them.

So that we have something to work with in our document library, I created several files (most with little content) in Acrobat, Excel, PowerPoint, Notepad (so, normal text files), and Word. (I did this on a PC running Office 2010 but saved the Office files in 2003–2007 format.) These files should give enough initial data to see how document libraries are used. If you don’t want to create files yourself (or can’t), you can find files in different formats on the Internet and use them.

Following are the files, the number of files, and the file types. The filenames indicate which company is associated with them:

- Excel (7) 2 HP, 3 IBM, 1 MS, 1 Oracle
- PDF (4) 2 IBM, 2 MS
- PowerPoint (1) MS
- Text (3) 2 HP, 1 MS
- Word (5) 2 HP, 3 MS

> **By the Way**
> Be patient. It won’t be long and you’ll see why I created files that are supposed to be from different companies.

We start by creating a new document library (instead of using the existing one, Shared Documents):

- 1. If you aren’t at the default page, click Home and select Site Actions > New Document Library.
- 2. Add a Name and Description.
- 3. Leave the default as Display on the Quick Launch but amend the second radio button pair so that we have versions allowed.

(If you forgot to do this—or want to fine-tune the Version settings—go to (Library) > Library Settings > Versioning Settings).

- 4. Leave the final drop-down at its default value. Notice that this specifies the type of document that will be created for this document library if you click New Document when opening the document library.

There is actually one good reason for having a special template here: if you are an administrator and want your users to use a different template when writing documents for a particular document library than they normally use.
One good reason for that is if you want them to always fill in some additional properties whenever they create a new Word document.
In that case, you create a Word document, add properties, and then give all those properties dummy values. You then save the Word document as a template (OurCompanyTemplate perhaps) and make sure that template is available in the drop-down that appears in Figure 7.10.

![](img/8848800c444aaa5bf129d069a35c3822_113_0.png)

FIGURE 7.10 Creating a document library

In this case, I left this at the default value of a Word document (see Figure 7.10).

- 5. Click Create.

## Alternative Methods for Uploading Files to a Document Library

You just learned two ways to upload items to a library. In this section, those methods apply to files being uploaded to a document library.

Because the methods are the same, there’s no point in repeating them here. Instead, let’s look at a couple of alternative methods.

One method involves opening the document library in one window and going to Library > Open with Explorer (which used to be known as the Explorer view). (See the left-most and upper-right part of Figure 7.11.) Then open Windows Explorer in another window and select the files you want to upload (lower-right part of Figure 7.11).

FIGURE 7.11 Copying files to a document library using Windows Explorer View

![](img/8848800c444aaa5bf129d069a35c3822_114_0.png)

> Don’t be confused by Figure 7.11. It is a screenshot that combines in one image the web pages of two different browser copies.

Often, you can just drag and drop the documents (in Figure 7.11). On a few client systems, however, this doesn’t work. In that case, select the files and then press Ctrl-C on the right side and Ctrl-V on the left (here, this is top) side (that is, copy and paste)—this alternative method always seems to work.

> Don’t worry if you see an error message after clicking Open with Explorer that says your client system isn’t suitable. Just try again. In almost all cases in which the client system isn’t suitable (such as if you use Safari for Windows), Open with Explorer isn't listed and can't be selected. So if it can be selected, it should work. If you keep getting this message, turn the IE Browser Protected Mode to Off.

Just as with the multiple-upload option in the user interface, you won't have yet had an option to fill in all fields with additional information about the documents being uploaded. All the system knows is that you uploaded the document, when, what the filename is (what kind of document it is), the file size, and a few more things we can't see in Figure 7.12.

![](img/8848800c444aaa5bf129d069a35c3822_115_0.png)

FIGURE 7.12 The refreshed All Documents view

After you copy the files, close the window you created by Open in Explorer and go back to the Book Document page. To see the files you have just uploaded to this page, refresh the page and you get the list of files you see in Figure 7.12.

The second main way to perform multiple uploads (there are some less-usual methods that I don't discuss) involves using local drives.

Here is an outline of how to use that second method:

- 1. Assign a document library to a local drive via a statement in the command line like this (where the URL of the document library is http://servername/xxx/doclib1):

```
Net use X: \\servername\xxx\doclib1
```

(If this isn’t enough explanation for you, ignore this method.)

- 2. Copy your files from (for instance) your PC My Documents folder to X: or use the following method using My Network Places:

  - Define the document library in My Network Places.
  - Open the My Network Places entry.
  - Copy and paste (or drag and drop if it works) the files from Windows Explorer to it.

> By the Way
>
> All the correct icons are visible in Figure 7.12 except for a PDF icon. Having the PDF icon missing in action is something that was a “feature” of the SharePoint v2 products, too. I expected the mistake to be corrected in the SharePoint v3 products, but it wasn’t. By the time the v4 products had come out, I’d given up expecting anything. I was right not to expect it because it’s still not there.

The problem mentioned in the “By the Way” sidebar is actually something the administrator can fix quickly by following the steps that follow:

- 1. Create (or find) a PDF image of the right size.
- 2. Go to the server.
- 3. Find the directory that contains the other images.
- 4. Copy the new PDF image to it.
- 5. Amend a file in another directory that lists file types (and adding a line for PDF files).

If you want more detailed instructions, track down a Microsoft article with more details: Go to www.microsoft.com and use the search term pdf icon sharepoint, which should give you KB article 837849.

## Summary

Here we looked at a picture library and a document library. It showed how files are uploaded to them, which data is available on those files, and how the files are displayed on the default page for the library.

## Q&A

Q. What is the point of adding metadata? I just want to quickly add content, so surely uploading a lot of files simultaneously is the best method even if I can’t in the same process add metadata.

A. Adding metadata both enables you to set up meaningful views (see Hour 8, “Creating and Using Views and Folders”) and to improve the quality of your searches (Hour 14, “Improving Searches”).

There’s a discussion later (in the section about folders in Hour 8) about why it’s not a good idea to attempt to replace the file system by uploading large quantities of files in bulk.

Q. You talked about creating a template for use in a document library. What are the steps for doing this?

A. Here is what you do:

- 1. Open the document library.
- 2. Choose Library.
- 3. Choose Library Settings.
- 4. Choose Advanced Settings (leftmost column).
- 5. Select Edit Template (second section down on the far-right of the screen). This opens the default template in Word, and you can amend it. (It’s probably an empty page: see what happens if you write a text into it like My New Template.
- 6. Save as the template with a new name (MyTemplate.dotx).

This saves the template in Forms alongside default.dot. (That is, both templates are stored in Forms, so default.doc is still available if you want to change back to it.) In this case the new template is a Word 2010 format template. To avoid this, follow the warning on saving the template to specify a template that is compatible with older versions.

You are then taken back to the Advanced Settings page, where you see the effect of the change. You need to change the name of the default template to MyTemplate.docx. Click OK.

Now when you click New in the document library, you see your new template (perhaps with your company logo) rather than the old standard one.
