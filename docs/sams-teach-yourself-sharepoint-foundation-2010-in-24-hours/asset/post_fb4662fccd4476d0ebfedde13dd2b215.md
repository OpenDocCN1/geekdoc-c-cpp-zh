
## Answers

- 1. The main difference is that a Library item must include a file.
- Document Libraries and other kinds of Libraries are thus storage locations for files and the metadata about those files. Other kinds of Lists contain data and cannot contain files. (They can however contain links to files if a file is required to add value to the data in the List.)

- 2. No. All Document Libraries are as shareable as the Document Library that Microsoft created in the Installation of SPF 2010 by using the Document Library List Type and choosing to call Shared Documents. It is just a name— they could have picked a better name in my opinion as this particular name has confused people in earlier versions too not just in SPF 2010.

## HOUR 7

## Creating and Using Libraries

### What You'll Learn in This Hour

- Understanding the different libraries
- Creating a picture library and a document library
- Different ways to add images and files

There are several different kinds of Libraries. This hour describes the differences between them and shows how to create a library and how to use it.

### Different Types of Libraries

The list of libraries shown in Figure 6.2 (in Hour 6, “Using Libraries and Lists”) contains the following four library types:

- Document library. Standard library type used for the majority of file types. This is the most commonly used library type.
- Form library. Designed to be a storage location for forms created in InfoPath 2010. When you create a form in InfoPath 2010 and “publish” it, it publishes to a form library.
- Wiki page library. Stores wiki pages.
- Picture library. Stores images (previously this was called an image library).

InfoPath 2010 is beyond this book’s scope, so Form Library is not discussed in this hour.

All these library types store files. Each type enables versioning to be specified, but they differ in the kinds of files that they are designed to store.

A picture library differs from a standard document library mainly in the way the files are presented. For example, a thumbnail view and a slide view are available in picture libraries. Neither would make sense in a document library.

> Hour 12, “Using Wikis and Blogs,” covers wiki pages.

### Creating and Using a Picture Library

In this section, we create a simple picture library and add images to it.

### Creating the Picture Library

To create the picture library, go to the default site and select Site Actions > More Options; then scroll down to see the image for Picture Library. Click the icon to select Picture Library, add the name My Own Photos (see Figure 7.1), and click Create. You now have an empty picture library (see Figure 7.2).

FIGURE 7.1 Creating a picture library

![](img/8848800c444aaa5bf129d069a35c3822_106_0.png)

FIGURE 7.2 An empty picture library

![](img/8848800c444aaa5bf129d069a35c3822_106_1.png)

You need to add some files to the picture library. The most common way to add files (and this goes for a document library) is to use the browser.

### Using the Single-Upload Method

To add files to your picture library using the single-upload method, you must first select the Upload option.

> Although here we use Upload to upload an image to a picture library, the technique is identical for uploading a single file to a document library; thus, these steps are not repeated when we discuss the document library. So even if you don't think you'll use a picture library, read through the instructions in this hour.

Here's how you can upload one document at a time:

- 1. Select Browse.
- 2. Find a suitable image file. (A suitable image file can be any image file you have available—for instance a .jpg file).
- 3. Select the image file.
- 4. Upload the image file.

Add some more images by repeating the preceding steps. At this point—in TV cook style—we've uploaded three images. Now I'll upload a fourth, still using the single-upload method (see Figure 7.3).

![](img/8848800c444aaa5bf129d069a35c3822_107_0.png)

When you add a single picture, you get the chance to add metadata. In this case, the fields that can be completed are those included in the picture library as it is delivered. As you add another picture, fill in some of the fields as in Figure 7.4 and press Save to complete the action.

FIGURE 7.4 A single picture with fields to fill in

![](img/8848800c444aaa5bf129d069a35c3822_108_0.png)

### Using the Multiple-Upload Method

You can simultaneously add several files to your picture library by using the Upload Multiple Files link that was an option in Figure 7.3.

> > For an alternative way to achieve the same result of uploading multiple files (instead of clicking the word Upload in Figure 7.2), select the small arrow to the right of the word Upload. A drop-down list displays with the options to Upload Picture or Upload Multiple Pictures.
> SharePoint Foundation 2010 often provides different ways to achieve the same result.

If you can't see the Upload Multiple Files link, you are not using Internet Explorer as your browser or your client is not running a suitable Office version on your client system. (The Office versions that make Upload Multiple Files visible are Office 2003 Pro, Office 2007, and Office 2010.)

Follow these steps to upload multiple files using the Upload Multiple Files link:

- 1. Choose Upload Multiple Files, as was shown in Figure 7.3.

Figure 7.5 is included so that you are not worried if you see it. (You might not see it. Don't worry about that, either!) If you don't see Figure 7.5, you instead loaded Microsoft Office Picture Manager directly (see Figure 7.6).

![](img/8848800c444aaa5bf129d069a35c3822_109_0.png)

**FIGURE 7.5** A request for authentication when starting Office Picture Manager

![](img/8848800c444aaa5bf129d069a35c3822_109_1.png)

**FIGURE 7.6** Choosing a directory in Office Picture Manager

You need certain Office versions on your client PC to use Multiple Upload, which has previously been mentioned; however, the fact that a multiple upload will load the Microsoft Office Picture Manager is yet another reason for that requirement.

The Office Picture Manager screen is likely to show you images from a directory that you don't want to select your photos/images from.

- 2. If the wrong directory displays, select Add Picture Shortcut (see Figure 7.6) to add to the My Picture Shortcuts list the directory containing the images you want.

In Figure 7.7, I've added (and selected) the MyPics2009 directory (see the left-most column).

FIGURE 7.7 Selecting pictures in Office Picture Manager

![](img/8848800c444aaa5bf129d069a35c3822_110_0.png)

- 3. Scroll down the central section to the photos you want to use. Select them by clicking the first one and Ctrl-clicking subsequent images.
- 4. Select Upload and Close. The pictures upload to the picture library, and the Office Picture Manager application closes.
- 5. Before returning to the picture library, the Picture Library Information screen offers you the chance to go back to the picture library to select more images to upload. In this case, click Go Back to My Own Photos on that screen to return to the picture library (see Figure 7.8).

Although we added metadata to one of those pictures, all the pictures look the same. Nothing indicates that one picture has metadata associated with it.

![](img/8848800c444aaa5bf129d069a35c3822_111_0.png)

**FIGURE 7.8** The picture library with content

### By the Way

As previously mentioned, if you select Upload Multiple Pictures, the pictures upload to the picture library with empty metadata fields. This is logical. Otherwise, uploading a number of pictures would mean “Stop! Give me metadata for picture 1; Stop! Give me metadata for picture 2;” and so on. The upload would take forever.

To see whether you have metadata, double-click a picture. If you want to amend or add metadata, select Edit Item in the menu line (see Figure 7.9).

![](img/8848800c444aaa5bf129d069a35c3822_111_1.png)

**FIGURE 7.9** Checking and adding metadata for a picture
