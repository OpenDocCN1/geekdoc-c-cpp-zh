Adding a new folder programmatically to an existing folder is as simple as using an `Add()` method that passes in the name of the folder, like this:

```
SPContext.Current.Web.Folders.Add("NewFolder");
```

Adding a new file to a folder is quite a bit more difficult, because it involves uploading a binary object (such as an Excel document) to the SharePoint database. The `SPFileCollection.Add()` method has a number of overloaded methods, but most of them involve uploading a byte array or a data stream.

Listing 8-5 is an example of a console application that adds a new file to a list, then updates the new list item by adding a title to it.

![](bbox=[0.055, 0.332, 0.105, 0.382])

# LISTING 8-5: AddFile.cs

```
using System;
using System.IO;
using Microsoft.SharePoint;

namespace Wiley.SixInOne
{
    class Program
    {
        static void Main(string[] args)
        {
            //Instantiate a new site collection object
            using (SPSite site = new SPSite("http://intranet/"))
            {
                //Get the list object inside the subsite
                SPWeb web = site.OpenWeb("sites/HR");
                SPFolder listFolder = web.Webs["Lists"].Documents[""].RootFolder;

                string folderUrl = web.ServerRelativeUrl + listFolder.Url;
                string fileUrl = folderUrl + "/Application.docx";

                FileStream stream = System.IO.File.Open(@"C:\Application.docx",
                    FileMode.Open);
                byte[] contents = new byte[stream.Length];
                stream.Read(contents, 0, (int)stream.Length);
                stream.Close();

                SPFile file = web.Files.Add(fileUrl, contents);

                SPListItem listItem = file.Item;
                listItem["Title"] = "Job Application";
                listItem.Update();

                web.Dispose();
            }
        }
    }
}
```