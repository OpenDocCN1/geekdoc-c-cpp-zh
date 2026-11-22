```
;extension=php_oci8.dll ;extension=php_openssl.dll ;extension=php_oracle.dll
;extension=php_pdf.dll ;extension=php_pgsql.dll ;extension=php_printer.dll
;extension=php_sablot.dll ;extension=php_snmp.dll ;extension=php_snmp.dll
;extension=php_sockets.dll ;extension=php_sybase_ct.dll ;extension=php_xslt.dll
;extension=php_yaz.dll ;extension=php_zlib.dll
:::: I added gd2 extension extension=php_gd2.dll
:::: I added ming support extension=php_ming.dll
:::: I added mysql extension extension=php_mysql.dll
```

Most of the extensions begin with a semicolon. This character acts like a comment character and causes the line to be ignored. To add a particular extension, simply eliminate the semi-colon at the beginning of the line. I usually put a comment in the code to remind myself that I added this extension.

XAMPP has default support for MySQL built in, but if not, you can fix this yourself as well.

Since I wrote this book before PHP 6 was standardized, I had to do more configuration than you should have to do. I added the php_mysql.dll extension. This allows support for the MySQL database language used in the second half of this book. Add support for that library by removing the semicolon characters from the beginning of the mysql line.

You can determine whether PHP added support for MySQL by looking again at the results of the phpinfo() function. If exposing the php_mysql.dll extension didn't work on its own, you may have to locate the libmysql.dll file and move it to the C:\Windows\directory.

I also added support for two graphics libraries that I occasionally use. The gd2 library allows me to build and modify graphics, and ming allows me to create Flash movies. Don't worry about exposing these files until you're comfortable with basic PHP programming. However, when you're ready, it's really nice to know that you can easily add to the PHP features by supporting new modules.

Take a look at the extension_dir variable in php.ini to see where PHP expects to find all your extension files. Any .dll file in that directory can be an extension. You can also download new extensions and install them when you are ready to expand PHP's capabilities. If something isn't working correctly, copy the DLLs from the PHP directory to the directory indicated by extension_dir.

There's no urgent need to add the extensions yet. Don't risk messing up your configuration unless you have a good reason. The configurations in XAMPP are a pretty good starting place.