![](bbox=[0.06, 0.03, 0.96, 0.62])

# Creating Secured PDF Documents

Some areas of business require documents to be securable. However, most document types don't have built-in ways of making them secure. They typically depend on hard drive encryption or using some type of software container that supports security. PDF, on the other hand, does have options for securing documents.

There are many options available to SAS customers for securing PDF documents, but the primary ones are OPTIONS PDFPASSWORD= and OPTIONS PDFSECURITY=. You'll note that these are system options, not ODS PDF options. This means that they will be applied to every ODS PDF document until they are turned off.

The first option, PDFPASSWORD, sets up to two passwords. The syntax is as follows.

```
OPTIONS PDFPASSWORD = ( OPEN='password' )
```