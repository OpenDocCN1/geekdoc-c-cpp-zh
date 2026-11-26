
FIGURE 1.5
Connecting to a new site in Classic FTP:

![](img/dc3540d1870e97001a88e6a215b15714_20_0.png)

- 2. Fill in each of the items shown in Figure 1.5 as follows:

  > The site Label is the name you'll use to refer to your own site. Nobody else will see this name, so enter whatever you want.

  > The FTP Server is the FTP address of the web server to which you need to send your web pages. This address will have been given to you by your hosting provider. It will probably be yourdomain.com, but check the information you received when you signed up for service.

  > The User Name field and the Password field should also be completed using information given to you by your hosting provider.

  > Don't change the values for Initial Remote Directory on First Connection and Initial Local Directory on First Connection until you are used to using the client and have established a workflow.

- 3. When you're finished with the settings, click OK to save the settings and establish a connection with the web server.

You will see a dialog box indicating that Classic FTP is attempting to connect to the web server. Upon successful connection, you will see an interface similar to Figure 1.6, showing the contents of the local directory on the left and the contents of your web server on the right.

![](img/dc3540d1870e97001a88e6a215b15714_21_0.png)

**FIGURE 1.6** A successful connection to a remote web server via Classic FTP

- 4. You are now *almost* ready to transfer files to your web server. All that remains is to change directories to what is called the *document root* of your web server. The document root of your web server is the directory that is designated as the top-level directory for your web content—the starting point of the directory structure, which you will learn more about later in this chapter. Often, this directory will be named `public_html` (as shown in Figure 1.6), `www` (also shown in Figure 1.6, as `www` has been created as an alias for `public_html`), or `htdocs`. This is not a directory that you will have to create because your hosting provider will have created it for you.

Double-click the document root directory name to open it. The display shown on the right of the FTP client interface should change to show the contents of this directory. (It will probably be empty at this point, unless your web hosting provider has put placeholder files in that directory on your behalf.)

- 5. The goal is to transfer the sample.html file you created earlier from your computer to the web server. Find the file in the directory listing on the left of the FTP client interface (navigate around if you have to) and click it once to highlight the filename.

- 6. Click the right-arrow button in the middle of the client interface to send the file to the web server. After the file transfer is completed, the right side of the client interface should refresh to show you that the file has made it to its destination.

- 7. Click the Disconnect button to close the connection, and then exit out of the Classic FTP program.

These steps are conceptually similar to the steps you will take anytime you want to send files to your web server via FTP. You can also use your FTP client to create subdirectories on the remote web server. To create a subdirectory using Classic FTP, click the Remote menu, and then click New Folder. Different FTP clients will have different interface options to achieve the same goal.

## Understanding Where to Place Files on the Web Server

An important aspect of maintaining web content is determining how you will organize that content—not only for the user to find, but also for you to maintain on your server. Putting files in directories will help you to manage those files.

Naming and organizing directories on your web server, and developing rules for file maintenance, is completely up to you. However, maintaining a well-organized server simply makes your management of its content more efficient in the long run.

## Basic File Management

As you browse the Web, you might have noticed that URLs change as you navigate through websites. For instance, if you’re looking at a company’s website and you click on graphical navigation leading to the company’s products or services, the URL will probably change from

http://www.companyname.com/

to

http://www.companyname.com/products/

or

http://www.companyname.com/services/

In the previous section, I used the term *document root* without really explaining what that is all about. The document root of a web server is essentially the trailing slash in the full URL. For instance, if your domain is *yourdomain.com* and your URL is http://www.yourdomain.com/, the document root is the directory represented by the trailing slash (/). The document root is the starting point of the directory structure you create on your web server; it is the place where the web server begins looking for files requested by the web browser.

If you put the sample.html file in your document root as previously directed, you will be able to access it via a web browser at the following URL:

```
http://www.yourdomain.com/sample.html
```

If you were to enter this URL into your web browser, you would see the rendered sample.html file, as shown in Figure 1.7.

![](img/dc3540d1870e97001a88e6a215b15714_23_0.png)

FIGURE 1.7 The sample.html file accessed via a web browser.

However, if you created a new directory within the document root and put the sample.html file in that directory, the file would be accessed at this URL:

```
http://www.yourdomain.com/newdirectory/sample.html
```

If you put the sample.html file in the directory you originally saw upon connecting to your server—that is, you did not change directories and place the file in the document root—the sample.html file would not be accessible from your web server at any URL. The file will still be on the machine that you know as your web server, but because the file is not in the document root—where the server software knows to start looking for files—it will never be accessible to anyone via a web browser.

The bottom line? Always navigate to the document root of your web server before you start transferring files.

This is especially true with graphics and other multimedia files. A common directory on web servers is called images, where, as you can imagine, all the image assets are placed for retrieval. Other popular directories include css for stylesheet files (if you are using more than one) and js for external JavaScript files. Or, if you know you will have an area on your website where visitors can download many different types of files, you might simply call that directory downloads.

Whether it's a ZIP file containing your art portfolio or an Excel spreadsheet with sales numbers, it's often useful to publish files on the Internet that aren't simply web pages. To make a file available on the Web that isn't an HTML file, just upload the file to your website as if it were an HTML file, following the instructions provided earlier in this chapter for uploading. After the file is uploaded to the web server, you can create a link to it (as you'll learn in later chapters). In other words, your web server can serve much more than HTML.

Here's a sample of the HTML code that you will learn more about later in this book. The following code would be used for a file named artfolio.zip, located in the downloads directory of your website, and link text that reads "Download my art portfolio!":

```
<a href="/downloads/artfolio.zip">Download my art portfolio!</a>
```

## Using an Index Page

When you think of an index, you probably think of the section in the back of a book that tells you where to look for various keywords and topics. The index file in a web server directory can serve that purpose—if you design it that way. In fact, that's where the name originates.

The index.html file (or just index file, as it's usually referred to) is the name you give to the page you want people to see as the default file when they navigate to a specific directory in your website. If you've created that page with usability in mind, your users will be able to get to all content in that section from the index page.

For example, Figure 1.8 shows the drop-down navigation and left-side navigation both contain links to three pages: Solutions Overview (the section index page itself), Connection Management, and Cost Management.
