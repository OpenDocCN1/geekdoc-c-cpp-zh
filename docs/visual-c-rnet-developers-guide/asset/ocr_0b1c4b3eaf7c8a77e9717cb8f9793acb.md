```
<TEXTAREA ROWS=11 COLS=60 NAME="Results">
</TEXTAREA><P><P>
<!-Create the two required buttons.->
<INPUT TYPE=button
NAME=cmdGetSingleName
VALUE="Get Single Name"
ONCLICK=cmdGetSingleName_Click ()>
<INPUT TYPE=button
NAME=cmdGetAllNames
VALUE="Get All Names"
ONCLICK=cmdGetAllNames_Click ()>
</FORM>
</BODY>
</HTML>
```

This example uses a five-step process for each function. First, you create an envelope. Second, you place data within the envelope. Third, you need to initialize the data. Fourth, you send and receive the data. Finally, you display the data on screen. The HTML code is difficult to optimize for a small screen because of the amount of data we need to display. We'll see later how you can overcome these problems without modifying the server side component

**Tip** Many developers now rely on the eXtensible HyperText Markup Language (XHTML) (http://www.w3.org/TR/xhtml1/) to work with PDAs. Using XHTML has the advantage of keeping the screens readable and small enough for a PDA. The disadvantage is that XHTML often makes desktop displays unusable or, at least, unfriendly. Make sure you choose between HTML and XHTML at the outset of your development project according to how you intend to use the Web pages later.

# Testing the Application

The Computer Name example doesn't work quite the same on a PDA as it does on the desktop. The reason is simple—a PDA lacks the screen real estate to display this application fully. Part of the testing process is to ensure the screen remains close to the original (to keep training costs down) while ensuring readability. Figure 10-1 shows the output from this example if you click Get Single Name.