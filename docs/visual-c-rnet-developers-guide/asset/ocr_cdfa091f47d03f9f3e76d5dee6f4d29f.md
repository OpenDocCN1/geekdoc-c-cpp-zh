this XML document is processed. A value of **no** means external documents could affect the processing of this document.

**Browser Alert** We won't discuss all of the XML tag attributes (declarations) in this chapter. You can find a complete listing of these attributes at http://www.w3.org/TR/REC-xml. For those of you who don't read specifications very well (or prefer not to), look at Tim Bray's annotated XML specification Web site at http://www.xml.com/xml/testxml.htm. Another good place to look is the XML.com Web site at http://www.xml.com/

Some developers don't include all of the XML tag attributes in their SOAP messages. So far, I haven't seen any problems with leaving the encoding and stand-alone attributes out of the picture. You should, however, always include the XML version number, if for no other reasons than to document your code and ensure that there are no compatibility problems with future SOAP implementations.

# Working with the SOAP Message

SOAP messages should look familiar to anyone who's worked with XML. The example shown in Figure 11-1 reveals several similarities between Web technology that you're already familiar with and SOAP. Notice that every entry has an opening and closing tag—that's the XML influence on SOAP, but this format also has its roots in the HyperText Markup Language (HTML) we're all familiar with. A SOAP message always appears within an envelope. The envelope can have a header, just as an HTML document would, but this isn't required. The message must have a body. The message content appears within the body, as shown in Figure 11-1. We're making a request of the **GetPerson** function for a person whose last name is Mueller and first name is John.

You can extend all of these tags. In fact, you'll likely extend most of them when creating standard SOAP messages. For example, the envelope tag will probably look something like this in a real message.

```
<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
```

The second parameter, in this case xmlns, is the namespace used for the envelope. A namespace reference tells where to find definitions for classes that contain functions used within the message. So, let's expand this principle to the **GetPerson** function mentioned previously. Here's what the body of the example message might actually look like:

```
<SOAP-ENV:Body xmlns:MyObj="http://www.mycompany.com/myobjects/">
<MyObj:GetPerson>
<LastName>Mueller</LastName>
<FirstName>John</FirstName>
</MyObj:GetPerson>
</SOAP-ENV:Body>
```

The xmlns tag contains the location of the MyObj object on your company server. This object contains the **GetPerson** function used in this example. As you can see, a SOAP message could quickly begin to look complex, but it's simple in design.

**Tip** Remember that you must always pair all XML and SOAP tags; there's always an opening and closing tag. In cases when you don't need to include any data