If the browser displays an error like this:

```
Warning: Cannot modify header information - headers already sent by
(output started at /var/www/OData/services/DerbyNames/
DerbyNamesQueryProvider.php:390 in /var/www/OData/Dispatcher.php on
line 205
```

edit the file /var/www/OData/services/DerbyNames/DerbyNamesQueryProvider.php by
removing line 326. In the version I have there is a bug putting an empty line at the end of the file
(after the ?>).

Save the file and then reload http://localhost/D... The XML document shown in Figure 3-32 should display.

With everything working correctly it is time to take advantage of OData features! First, use JSON
instead of XML to reduce the size of the data returned by the OData service calls. To change the
format to JSON, use the following URL:

```
http://localhost/DerbyNames.svc/DerbyNames?$format=json
```

This time the browser displays the raw JSON, as shown in Figure 3-33.

![](bbox=[0.14, 0.48, 0.8, 0.87])

FIGURE 3-33: JSON output from service