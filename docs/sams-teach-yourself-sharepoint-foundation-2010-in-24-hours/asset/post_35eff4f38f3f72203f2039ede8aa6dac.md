
## PART III

## Working with Office Products

- HOUR 15 Using Different Versions of the Main Office Products with SPF 2010 223
- HOUR 16 Using Outlook 2010 with SPF 2010 241
- HOUR 17 Sharing OneNote 2010 or OneNote 2007 Notebooks with SPF 2010 257
- HOUR 18 Sharing Access 2010 Tables with SPF 2010 273
- HOUR 19 Producing a Report from a Single SPF 2010 List 291
- HOUR 20 Creating a Report from Several SPF 2010 Lists 307

This page intentionally left blank

## Using Different Versions of the Main Office Products with SPF 2010

### What You'll Learn in This Hour

- Stating the rules for the interaction of Office products with SharePoint products
- Storing documents in document libraries
- Creating document workspaces in Office 2003 and Office 2007
- Differentiating between the workspaces in Office 2003 and Office 2007
- How files attached to Outlook 2003 and Outlook 2007 email messages can be stored in a SPF 2010 site

This is the first of a number of hours about the inter-relationship between SPF 2010 and Office products. At first glance, the bullet points at the start of this hour look out of place in a book written about a SharePoint 2010 product, which mostly considers the interaction between various Office 2010 products and SPF 2010. The explanation is a simple one—what is covered in these is functionality that has been removed from Office 2010. It is thus available only for users of previous Office products.

This book, unlike some others, does not start with the assumption that all the users accessing SPF 2010 systems are also using Office 2010 on their PCs; therefore, there is coverage in the book of both Office 2003 and Office 2007 where it is warranted. The now missing functionality was both important and useful, so I spend time in this hour covering it in depth.

## Office Products and SPF 2010: The Rules

The interaction between an Office product and a SharePoint site varies depending on which version of Office and SharePoint you use. In this section, I define the “rules.”

The standard rule is that the full functionality available in each Office version works only with the equivalent SharePoint version:

- To get the most out of SharePoint Team Services (STS) 2001, you need to run Office XP on your client.
- To get the most out of WSS 2.0, you need to run Office 2003.
- To get the most out of WSS 3.0, you need to run Office 2007.
- To get the most out of SPF 2010, you need to run Office 2010.

The second rule is that all the Office versions are backward-compatible. If you use STS and Office 2010, Office 2007, or Office 2003, you have the same functionality you had with Office XP but no more. Whereas if you use WSS 2.0 and Office 2010 or Office 2007, you have the same functionality you had with Office 2003, but no more; naturally if you use WSS 3.0 with Office 2010, you got the same functionality you had with Office 2007 but no more.

There are also a couple of exceptions to the preceding rules: The first exception is that any Office application might offer no more functionality when used with SharePoint than an earlier version of that particular Office application. The second—and perhaps less-expected—exception is that a later Office application might offer less functionality with SharePoint than an earlier version. This is rare; although worryingly at the time of writing several Office 2010 applications have lost functionality when working with SharePoint sites compared to the equivalent Office 2007 product. (See the “Creation of Document Workspaces” and “Files Attached to Outlook” sections at the end of this hour for two examples of this.)

This hour starts by looking at Word, Excel, and PowerPoint. Despite being principal Office applications, their functionality, when used with SPF 2010, has hardly changed since Office 2003 (or Office 2007).

Let’s investigate three main interaction areas of these Office products with SPF 2010:

- Storing documents in document libraries
- Creating document workspaces
- Adding attachments to Outlook messages

## Storing Documents in Document Libraries

You might ask, “It’s obvious that you can store Word (and so on) documents in a document library, so why discuss that?” The answer is that when these documents are stored in a document library, some differences exist as compared to the way other document types are stored in document libraries.

These differences are

- Edit available in Microsoft Word/Excel/PowerPoint but not in Acrobat
- Standard Word/Excel/PowerPoint templates available for use (and more, see the “Available Templates” section)
- SPF 2010 column information included with the Word/Excel/PowerPoint file

## Different Editing Options

The most obvious difference is that there is an “Edit in Microsoft XXX” (where XXX is Word, Excel, or PowerPoint depending on what kind of file it is) entry in the drop-down when you click the area to the right of a Word, Excel, or PowerPoint document’s name in a view (see Figure 15.1).

![](img/8848800c444aaa5bf129d069a35c3822_241_0.png)

FIGURE 15.1 Edit in Microsoft Word

When selecting an Acrobat file in the same library, there is no equivalent Edit in Acrobat option (see Figure 15.2). This is true even if you have the commercial version of Acrobat that enables changes and saving.

There is no PDF icon in Figure 15.2. To add it, get a pdf icon from the document at http://www.adobe.com/misc/pdfc/TM_GuideforThirdPartiesFinalPrint.pdf. Then scale it to 16 x 16 pixels, and save it as a gif file (icpdf.gif). (The icon is in the “Adobe PDF File Icon” section of that paper that also gives the rules for its use on websites.) Then save it to the server at C:\Program Files\Common Files\Microsoft Shared\web server extensions\14\TEMPLATE\IMAGES.
Open C:\Program Files\Common Files\Microsoft Shared\web server extensions\14\TEMPLATE\XML\DOCICON.XML in Notepad; copy the PNG row and change (twice) PNG to PDF. Save. Finally, run iisreset in the command line.

FIGURE 15.2
No edit capability in Adobe Acrobat

![](img/8848800c444aaa5bf129d069a35c3822_242_0.png)

By the Way

## Available Templates

A Document Library has a New Document function. When this is used an empty document is created that uses template specified when the Document Library was created. The only applications for which templates are included in the SPF 2010 installation are all Office products.

To see the list of available templates, create a new document library by going to Site Actions in the menu line tab and then selecting More Options. If you want to create a document library, give it a name and then select More Options (in that screen this time).

The list of possible templates is displayed as in Figure 15.3.

FIGURE 15.3
List of document library templates

![](img/8848800c444aaa5bf129d069a35c3822_242_1.png)

The four items at the end of the list were also available (the OneNote template was of course for 2007 and not for 2010) in the previous versions of SharePoint. It’s perhaps indicative of the usual use of templates—namely for Office products—that I thought at first were new features of the SPF 2010/SPS 2010 implementation!

Figure 15.4 shows what happens if you use New Document while in a document library that has the web part page template specified.

![](img/8848800c444aaa5bf129d069a35c3822_243_0.png)

FIGURE 15.4 Creating a new web part page via a template of document library templates

You have the full options that would be available to you if you went through the normal (and longer) process of Creating a web part page and then specifying this document library to contain it.

> By the Way
> This is a good use of the document library template function. The best practice when creating web part pages is that they are stored in a single document library that contains only web part pages. To do this you need to create a new document library. Specifying a different template to the default Word template for that document library takes a single click, once. Yet this saves several clicks every time a web part page is later created in that document library.

There are different templates in Figure 15.3 for the Excel/PowerPoint/Word file types for the 97–2003 format (.doc) and for the 2007–2010 file format (.docx). That isn't a major problem because the administrator will know which file format he can use in his company. The problem with these templates is that they aren't typically as straightforward as the web part page example was. There are a couple of reasons:

- Creating a New document using such a template often requires logging in to the server.
- When you say that you are saving to a SharePoint site's document library (see Figure 15.5), it works straightforwardly only if you have already done saves to that document library from the client PC. If the site and document library you want to save isn't already listed in the Recent Locations section that you see after clicking Save to SharePoint, as shown in Figure 15.5, you need to write in the http:// address of the server + document library (plus the filename you want to use) when saving the file. Some users won't be happy having to do this.

To avoid the possible need for manually entering the document library's URL in the Save field following the use of New Document, encourage your users to create their
