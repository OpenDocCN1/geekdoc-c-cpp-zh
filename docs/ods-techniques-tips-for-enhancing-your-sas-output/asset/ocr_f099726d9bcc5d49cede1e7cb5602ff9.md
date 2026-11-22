are having problems. Output 2.3 shows the log output with the DEBUG option turned on.

# **Output 2.3: Debug output from the SAS log when using the FTP libname engine for ODS output**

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

# **The ODS Path Macro Variable**

The ODS path holds the locations of all of the template stores that can be used for table, style, graph, and tagset templates. The default ODS path is SASUSER.TEMPLAT(UPDATE) SASHELP.TMPLMLST(READ), where SASUSER.TEMPLAT is used to store your personal templates and SASHELP.TMPLMLST holds the templates shipped with SAS. Some users will change the ODS path in order to store templates in other locations that may be shared with other users at their site. Others may change the path to load templates from a location temporarily, then change it back.