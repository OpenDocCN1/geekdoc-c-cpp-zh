# 5.6 Creating RTF Output

Rich Text Format (RTF) was developed by Microsoft for document interchange. When you create RTF output, you can copy it into a Word document and edit or resize it like other Word tables. Sending output to the RTF destination is similar to sending it to the HTML destination except you use the ODS RTF statement.

**ODS statement** The general form of the ODS statement to open RTF files is

```
```
ODS RTF FILE = 'filename.rtf' options;
```
```

Unlike HTML, there is only one kind of RTF file, a file containing output. Here are some of the most commonly used options for this destination:

+   - **BODYTITLE** — puts titles and footnotes in the main part of the RTF document instead of in Word headers or footers.
+   - **COLUMNS = n** — requests columnar output where n is the number of columns.
+   - **SASDATE** — by default, the date and time that appear at the top of RTF output indicate when the file was last opened or printed in Word. This option tells SAS to use the date and time when the current SAS session or job started running.²
+   - **STARTPAGE = value** — controls page breaks. The default value, YES, inserts a page break between procedures. A value of NO turns off page breaks. A value of NOW inserts a page break at that point.
+   - **STYLE = style-name** — specifies a style template. The default is RTF.

The following statement tells SAS to send output to the RTF destination, save the results in a file named AnnualReport.rtf, and use the SANSPRINTER style:

```
```
ODS RTF FILE = 'AnnualReport.rtf' STYLE = SANSPRINTER;
```
```

ODS statements are global, and do not belong to either DATA steps or PROC steps. However, if you put them in the wrong place, they won't capture the output that you want. A good place to put the first ODS statement is just before the step (or steps) whose output you wish to capture.

Here is the ODS statement which closes the RTF file.

```
```
ODS RTF CLOSE;
```
```

Put this statement after the step (or steps) whose output you wish to capture, and following a RUN statement.

**Example** Here again are data about average lengths, in feet, of selected whales and sharks.

```
```
beluga whale 15  dwarf shark .5  basking shark 30  humpback whale 50
 whale shark 40  blue whale 100  killer whale 30  mako shark 12
```
```