
ODS HTML CLOSE;
ODS PDF CLOSE;

Figures 2.11 and 2.12 show the output in ODS HTML and ODS PDF, respectively.

Figure 2.11: ODS HTML output demonstrating inline formatting

![](img/04d1444625f83101f990f6a952c7f087_37_0.png)

Figure 2.12: ODS PDF output demonstrating inline formatting

![](img/04d1444625f83101f990f6a952c7f087_37_1.png)

You are not limited to putting inline functions in titles. All titles and data elements go through the same processing, so you can add similar formatting inside your data cells by using the inline function syntax in your data values.

## Inserting Special Characters

Inserting special characters into your reports uses the inline function syntax described in the previous tip. There are several built-in functions names for special characters that are more common. In addition, there is a unicode function to insert arbitrary unicode characters. The most commonly used special characters are Greek characters. They are available simply as the name of the character spelled out (e.g., ALPHA, BETA, GAMMA, DELTA, etc.). For uppercase characters, you add “_U” as a suffix to the name (i.e., ALPHA_U, BETA_U, GAMMA_U, DELTA_U, etc.). For example, to print an Alpha character, you would enter the following in your title or data string.

```
^unicode alpha}
```

This is assuming that your ODS escape character is set to ‘^’.

For arbitrary Unicode characters, you can specify the Unicode decimal value in the unicode function. The decimal values can be obtained many places on the Internet such as http://www.unicode-table.com/. Let’s say we wanted to print a check mark. The Unicode value for that character is 2714 (there are more Unicode check marks, but this one will work for our example). We then use the unicode function as follows to print a check mark.

```
^unicode 2714}
```

Some other common codes that you may be interested in are greater-than or equal to (2265), less-than or equal to (2264), and not equal to (2260). Let’s put a check mark character into some SAS code so we can run it and see the results.

```
/* Set the ODS escape character */
ODS ESCAPECHAR '^';
```

```
/* Create a title with a check mark character in it */
TITLE '^{unicode 2714} Class Information';
```

```
/* Generate some output */
ODS PDF;
```

```
PROC PRINT DATA=sashelp.class(obs=3);
RUN;
```

```
ODS PDF CLOSE;
```

Figure 2.13 shows the output.

Figure 2.13: ODS PDF including a check mark character in the title

## Class Information

| Obs | Name | Sex | Age | Height | Weight |
|---|---|---|---|---|---|
| 1 | Alfred | M | 14 | 69.0 | 112.5 |
| 2 | Alice | F | 13 | 56.5 | 84.0 |
| 3 | Barbara | F | 13 | 65.3 | 98.0 |

## Generating Output Using Internet Services

Generating output to a file is the most common way of using ODS, but sometimes you may want to send the report automatically using email or publishing it to an FTP server. This section demonstrates these techniques.

### Emailing Output

This isn't so much an ODS tip as it is a FILENAME tip. You can create a fileref that writes to email rather than to a plain file. You then use this fileref on the FILE= option of the ODS destination. The first thing you should do though is to configure an email server. This can be done using the EMAILSYS and EMAILHOST system options.

```
OPTIONS EMAILSYS=SMTP EMAILHOST='mail.company.com';
```

Then using the FILENAME statement we create an email-based fileref.

```
FILENAME eoutput EMAIL TO='my.address@myemail.com'
SUBJECT='Here is a copy of my report'
FROM='me@myemail.com'
CONTENT_TYPE='text/html';
```

This creates a fileref of the name “eoutput”. You can now use that on the ODS HTML statement to email the report.

```
ODS HTML FILE=eoutput;
PROC PRINT DATA=sashelp.class(OBS=3);
RUN;
ODS HTML CLOSE;
```

To send a report as an attachment rather than an HTML formatted message, you would use the following code. This is handy when you want to send a report that a mail client couldn’t read natively like HTML or plain text. You will want to use this technique for mailing output formats such as PDF or RTF. This is a two-step process. The first is creating the output; the second is sending it using the DATA step.

```
/* Create output file */
ODS PDF FILE='attachment.pdf';
PROC PRINT DATA=sashelp.class(OBS=3);
RUN;
ODS PDF CLOSE;
```

```
/* Email it as an attachment */
FILENAME attach EMAIL TO='my.address@myemail.com'
     SUBJECT='See attachment for my report'
     FROM='me@myemail.com'
     ATTACH='attachment.pdf'
     CONTENT_TYPE='application/pdf';
```

```
DATA _NULL_;
FILE attach;
PUT 'Here is the report I promised you.';
RUN;
```

Figure 2.14 shows a screen shot of the HTML report in a mail client.

Figure 2.14: Apple Mail displaying an ODS HTML formatted email message

![](img/04d1444625f83101f990f6a952c7f087_41_0.png)

### Sending Output to an FTP Server

In addition to being able to send output to email (as demonstrated in the previous tip), you can also send output to an FTP server. This technique is just like the email technique except that you use the FTP access method of the FILENAME statement rather than email. To do this, your FILENAME statement will look like the following.

```
FILENAME ftpout FTP '/path/to/remote/file.html'
    HOST='ftp.server.com'
    USER='username' PASS='password'
    RECFM=S; * PROMPT DEBUG;
```

Just as before, we use this fileref on our ODS destination statement in the FILE= option.

```
ODS HTML FILE=ftpout;
```

```
PROC PRINT DATA=sashelp.class(OBS=3);
RUN;
```

```
ODS HTML CLOSE;
```

The PROMPT option can be used to prompt for login information if necessary. The DEBUG option can be used to display information about the FTP connection in case you are having problems. Output 2.3 shows the log output with the DEBUG option turned on.

### Output 2.3: Debug output from the SAS log when using the FTP libname engine for ODS output

```
NOTE: Writing HTML Body file: FTPOUT
NOTE: 220 (vsFTPd 2.0.1)
NOTE: <<< 220 (vsFTPd 2.0.1)
NOTE: >>> USER username
NOTE: <<< 331 Please specify the password.
NOTE: >>> PASS XXXXXXXXX
NOTE: <<< 230 Login successful.
NOTE: >>> PORT 10,40,11,189,221,70
NOTE: <<< 200 PORT command successful. Consider using PASV.
NOTE: >>> TYPE I
NOTE: <<< 200 Switching to Binary mode.
NOTE: >>> PWD
NOTE: <<< 257 "/users/username"
NOTE: >>> STOR file.html
NOTE: <<< 150 Ok to send data.
NOTE: User username has connected to FTP server on Host ftp.server.com .
...
NOTE: <<< 226 File receive OK.
NOTE: >>> QUIT
```

In addition to standard FTP, it is also possible to write to an SFTP server using the SFTP access method in a similar manner.

## The ODS Path Macro Variable

The ODS path holds the locations of all of the template stores that can be used for table, style, graph, and tagset templates. The default ODS path is SASUSER.TEMPLAT(UPDATE) SASHELP.TMPLMST(READ), where SASUSER.TEMPLAT is used to store your personal templates and SASHELP.TMPLMST holds the templates shipped with SAS. Some users will change the ODS path in order to store templates in other locations that may be shared with other users at their site. Others may change the path to load templates from a location temporarily, then change it back.

This last technique of changing the ODS path temporarily can cause some headaches in that in order to change it back to what it was previously, you have to know what the path was initially. You can print the ODS path information using the following statement.

```
ODS PATH SHOW;
```

However, this doesn't help in automated processes because it just goes to the log. Luckily, there is a read-only macro variable that contains the ODS path information. The macro variable name is SYSODSPATH. Not only does it contain the path information, but it does it in the same syntax that the ODS PATH statement uses. Here is the output from '%PUT &SYSODSPATH;'.

```
SASUSER.TEMPLAT(UPDATE) SASHELP.TMPLMST(READ)
```

Here is an example of swapping out the ODS PATH using the SYSODSPATH macro variable.

```
/* Display default path */
ODS PATH SHOW;
```

```
/* Store a copy of the current ODS path */
%LET MYPATH=&SYSODSPATH;
```

```
/* Change the path to something else */
ODS PATH SASHELP.TMPLMST(READ);
ODS PATH SHOW;
```

```
/* ... Do operations that require new path ... */
```

```
/* Change the ODS path back to the initial value */
ODS PATH &MYPATH;
ODS PATH SHOW;
```

Here is the log output showing that the ODS path was changed and changed back. Obviously, you would run whatever code required the alternate ODS path between changing it and setting it back. This isn't something everyone would need to do, but it's a handy tip for when the occasion comes up.

Here is the original ODS path:
