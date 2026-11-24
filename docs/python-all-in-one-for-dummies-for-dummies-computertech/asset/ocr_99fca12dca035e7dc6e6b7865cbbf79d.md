# # CONVERTING EXCEL TO JSON

In case you're wondering, to convert that sample Excel spreadsheet to JSON, set your browser to www.convertcsv.com/csv--to--json.htm and follow these steps:

+   1. In Step 1, open the Choose File tab, set the Encoding to UTF-8, click the Browse button, select your Excel file, and click Open.
+   
+   2. In Step 2, make sure the First Row is Column Names option is checked and set Skip # of Lines to 1 to skip the column headings row.
+   
+   3. In Step 5, click the CSV to JSON button.
+   
+   4. Next to Save Your Result, type a filename then click the Download Result button.

The file should end up in your Downloads folder (or to whatever location you normally download) with a .json extension. It's a plain text file so you can open it with any text editor, or a code editor like VS Code. The converter automatically skips empty rows in Excel files, so your JSON file won't contain any data for empty rows in a spreadsheet. If you often work with Excel, CSV, JSON, and similar types of data, you may want to spend some time exploring the many tools and capabilities of that http://www.convertcsv.com/ website.

![](bbox=[0.211, 0.513, 0.773, 0.742])

As you can see in the image, Firebase also has an Export JSON option that downloads the data to a JSON file to your computer. We did this. Figure 2-4 shows how the data looks in that downloaded file. You can tell that one is a keyed JSON file because each chunk of data is preceded by a unique key, like -LA0qAyxxiPw6vgPXBMZ followed by a colon. You can work with both keyed and un-keyed JSON files in Python.