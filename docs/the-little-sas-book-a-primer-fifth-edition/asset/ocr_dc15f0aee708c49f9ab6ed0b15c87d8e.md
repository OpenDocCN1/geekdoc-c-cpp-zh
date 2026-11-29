**Example** Here again are data about average lengths, in feet, of selected whales and sharks.

```
```
beluga whale 15   dwarf shark .5   basking shark 30   humpback whale 50
whale shark 40   blue whale 100   killer whale 30   mako shark 12
```
```

The following program produces two pieces of output: one from PROC MEANS and one from PROC PRINT. There are three ODS statements. The first ODS statement selects the style D3D and then opens files for the body, frame, and table of contents. The second ODS statement turns off procedure titles. The third ODS statement closes the files.

```
```
* Create the HTML files and remove procedure name;
ODS HTML STYLE = D3D BODY = 'c:\MyHTMLFiles\Marine.html'
    FRAME = 'c:\MyHTMLFiles\MarineFrame.html'
    CONTENTS = 'c:\MyHTMLFiles\MarineTOC.html';
ODS NOPROCTITLE;
DATA marine;
   INFILE 'c:\MyRawData\Lengths.dat';
   INPUT Name $ Family $ Length @@;
RUN;
PROC MEANS DATA = marine MEAN MIN MAX;
   CLASS Family;
   TITLE 'Whales and Sharks';
RUN;
PROC PRINT DATA = marine;
RUN;
ODS HTML CLOSE;
```
```

Here is what the MarineFrame.html file looks like when viewed in a browser. The table of contents appears on the left and the procedure results appear on the right.

![](bbox=[0.294, 0.514, 0.765, 0.782])