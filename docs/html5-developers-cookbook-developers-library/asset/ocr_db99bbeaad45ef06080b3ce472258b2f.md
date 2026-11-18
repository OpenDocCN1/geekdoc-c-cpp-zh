![](bbox=[0.27, 0.105, 0.795, 0.315])

Figure 14.4 Sample output showing email addresses read from the file after being added

versions of Chrome. Then the script uses the seek method of the file writer to move the location to the end of the file based on the length property, and you then call the write command to add the blob in a text format. Note that you add an HTML break, <br/>, at the end of each email address when you append the address to the file. This is purely for ease of use in displaying multiple email addresses in the div when the file is read. You could format the data of the file in a layout that best fits your information. Upon completing the write out to the file of the new email address, the script triggers a read to update the list displayed on the page.

Lastly, the script provides a removal option for the file, which calls remove on the FileEntry. This will remove the file from the file system. If you leave the page and return without removing the file, the file will persist since you asked the file system for the file to be persisted with the webkitRequestFileSystem call. The months ahead should see quite a bit of forward progress with these specifications, and it is expected that the various browser manufacturers will begin to incorporate the File API: Directories and System API and the File API: Writer API more.

# Summary

In this chapter, the recipes demonstrated how to view file attributes and read files through the new File API in the client browser. In addition, you learned about some of the newer file specifications, which will add functionality beyond just reading files. By shifting the workload that would normally have to be performed through server-side processing to the client browser, you can distribute the processing to client machines and improve the overall experience of the visitor.