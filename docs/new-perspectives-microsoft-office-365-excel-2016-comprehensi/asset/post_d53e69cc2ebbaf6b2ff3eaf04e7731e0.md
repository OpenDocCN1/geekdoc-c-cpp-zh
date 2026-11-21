
## Figure 12-18 Signed workbook

![](img/bfb362756a85d7209eea121a5a434438_795_0.png)

TIP To create an invisible signature, click the Protect Workbook button on the Info page and click Add a Digital Signature.

After the document has been signed, it will be marked as final, and further editing will be discouraged. If additional edits are made to the document, the digital signature is no longer valid, and this fact is noted on the workbook's Info screen. By creating and signing off with a digital signature, Marta lets other users know that she has signed off on and supports this workbook and that subsequent changes to her workbook by other users will not be attributed to her.

## Creating Digital Certificates

If you cannot obtain a digital certificate from a third party, you can create your own self-signed certificate, which is a certificate created and signed by the person it certifies. Because a self-signed certificate is not created and maintained by a trusted authority, it lacks the safeguards associated with third-party certificates. For example, you would never use a self-signed certificate on an e-commerce site or with any transaction that involves personal information such as credit card or Social Security numbers.

Self-signed certificates are useful for developers who create sample documents and applications and don't want to pay hundreds of dollars a year for a third-party certificate. They can also be used with projects that don't involve personal or confidential information in which all of the parties involved are well known to each other.

To create a self-signed certificate with Microsoft Office, go to the Program Files > Microsoft Office > root > Office16 folder and run the SELFCERT.exe program. You will be asked to provide a name for the certificate (usually your own name). The certificate will then be available to your Excel workbooks for digital signing. Note that a self-signed certificate authenticates the document only for the local computer and not for other computers or networks.

If you want to remove or edit your certificate, use the Windows Certification Manager by running the certmgr.msc program from the Search the web and Windows or Ask me anything box (Windows 10) or the Windows Run command (Windows 8). The Certification Manager will list all of the third-party and self-signed certificates installed on your computer and provide commands to edit or remove them.

Now that Marta has completed the process of reviewing and editing the financial report, she will begin distributing that data among the wider group of Cooking Craft employees. Some of these users do not work with Excel. Because they prefer to receive this type of information in Word documents or PowerPoint slides, you'll need to make her workbook available in other programs.

## Integrating Excel with Other Office Applications

With Microsoft Office, you can create a document that combines objects from several different programs. An object is anything that appears on your screen that can be selected and manipulated, such as a table, a picture, a chart, a cell, a worksheet, or even Excel itself. For example, it is very common to create a Microsoft Word document that contains an Excel table or chart, or a PowerPoint slide that displays part of a Word document or an Excel workbook. These documents involve source files and destination files. A source file contains the object that is displayed in the destination file. Integrated documents are easy to create in Office because all Office programs share a common interface and can read each other's file formats. Figure 12-19 describes the three ways to integrate a document—copying and pasting, linking, and embedding. Each method has advantages and disadvantages.

Figure 12-19 Integration methods

| Method | Description | When to Use |
| :--- | :--- | :--- |
| Copying and pasting | Inserts an object into a file | You want to exchange the data between the two files only once. If the source file changes, that change is not reflected in the destination file. |
| Linking | Displays an object in the destination file, but only stores the location of the source file | You need to ensure that the data will be current and identical in both the source and destination files. Any changes made to the source file will be reflected in the destination file. |
| Embedding | Displays and stores an object in the destination file | You want the object to become a part of the destination file. Any changes made in the source file are not reflected in the object. |

You can copy text, values, cells and ranges, and even charts and graphics from one program and paste them in another program using the Windows copy and paste features. When you paste an object from the source file, it becomes part of the destination file, but the pasted object is static and has no connection to the source file. If you want to change the pasted object, you must do so within the destination file. For example, an Excel table pasted into a Word document can be edited only in the Word document. Any changes made in the original Excel workbook have no impact on the Word document. For this reason, pasting is used only for one-time exchanges of information.

## Object Linking and Embedding

If you want to create a live connection between the source file and the destination file, you must use object linking and embedding. Object linking and embedding (OLE) refers to the technology that allows one to copy and paste objects, such as graphics files, cells and ranges, and charts, so that information about the program that created the object is included with the object itself. The objects are inserted into the destination file as either linked objects or embedded objects. A linked object is stored within the destination file and remains connected to the source file. If you make a change to the source file, that change will be reflected in the destination file. On the other hand, an embedded object is stored within the destination file and is no longer part of the source file. In the case of an embedded chart, the destination file will store not only the chart image but also any data values on which the chart is based. Figure 12-20 illustrates the difference between linking and embedding.

Figure 12-20 Embedding contrasted with linking

![](img/bfb362756a85d7209eea121a5a434438_797_0.png)

When you paste an object into an Office document, you have the choice of either keeping the formatting applied in the source document or using the formatting styles defined in the destination document. Figure 12-21 summarizes some of the different paste options available in Microsoft Office.

Figure 12-21 Paste options

| Icon | Paste Option |
|------|-------------|
| ![Icon] | Keep the formatting applied to the object in the source file. |
| ![Icon] | Use the styles used in the destination file. |
| ![Icon] | Link to the source file and keep the formatting from the source file. |
| ![Icon] | Link to the source file and keep the styles used in the destination file. |
| ![Icon] | Paste the object as a graphic image. |
| ![Icon] | Paste only the text from the object. |

### Inserting a Screenshot

Another way to share content between files is by taking a screenshot of the open file. Microsoft Office includes a tool to capture and insert images from your computer screen. To capture a screen image, click the Insert tab on the ribbon, and then click the Take a Screenshot button in the Illustrations group. If you have more than one window open, a gallery displays thumbnails of each window, and you can choose to take a screenshot of one of these open windows. You can click the Screen Clipping button to select a portion of an open window for the screenshot.

Unlike linking and embedding, inserting a screenshot does not insert the actual data from the document. Because a screenshot inserts only the image of that document as a picture, you should use screenshots for content that is not going to change. For data that will be edited or to allow users to access Microsoft Office tools to manipulate the data, choose linking or embedding the data rather than inserting a screenshot.

Marta wants you to insert part of the financial summary from the Financial Report workbook into a staff memo she is preparing for Gail Hawkes, who is coordinating the documents for the annual stockholders’ meeting. Rather than pasting the data each time she modifies the report, she wants to create a link between her Excel workbook and her Word document so that any subsequent edits she makes to the workbook also appear in the document. You will open both files, copy the Excel data, and then paste the data as a link in the Word document.

- ### To link the Word document to the table in the Excel workbook:

- 1. Open the Hawkes Word document located in the Excel12 > Module folder included with your Data Files, and then save the document as Hawkes Memo in the location specified by your instructor.
- 2. At the top of the page, enter your name in the From line and enter the date in the Date line.
- 3. Open the Income workbook located in the Excel12 > Module folder included with your Data Files, and then save the workbook as Income Report in the location specified by your instructor.
- 4. In the Documentation worksheet, enter your name and the date.
- 5. Go to the Income Statement worksheet, and then copy the range A3:D15.
