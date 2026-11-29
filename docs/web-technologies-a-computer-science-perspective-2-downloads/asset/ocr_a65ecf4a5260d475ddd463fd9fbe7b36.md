named fromDollars and will have one accessor named double_1 representing a value of type double.

Figure 9.22 shows a SOAP request from the currency converter client to the server.

The RPC request struct in this example is encoded using the SOAP data-encoding rules, as indicated by the values specified for the use and encodingStyle attributes of the appropriate soap:body in Figure 9.20. In this form of data encoding (discussed in more detail in the next subsection), the name of the struct/operation is qualified with a namespace prefix, but the accessor/parameter names are not qualified. So, in Figure 9.22, the operation name fromDollars is qualified (with a prefix associated with the targetNamespace specified within the types element of the WSDL document for this web service [Figure 9.17]) while the parameter name double_1 is not qualified. In a SOAP data encoding, simple XML Schema data types are represented using the XML Schema representation rules; the string 1.0 is, of course, a valid XML Schema representation of a value of the simple type double.

As an aside, note that the SOAP-encoded markup uses namespaces in a nonstandard way. For example, if a standard XML parser read the document of Figure 9.22, it would assume that double_1 is in no namespace, since double_1 is not prefixed and a default namespace is not declared in this document, even though double_1 is actually in the n50 namespace. For this reason and others, web services implementations are expected to increasingly favor a so-called literal encoding—that is, an encoding conforming with the XML schema contained in the web service’s WSDL—over SOAP 1.1 encoding of data.

A literal encoding is indicated within a WSDL by specifying literal for the use attribute of a soap:body element. You can learn more about literal encodings from the WSDL 1.1 technical report [W3C-WSDL-1.1], and about JAX-RPC (and therefore JWSD) support for literal encoding in the JAX-RPC specification [SUN-JAXRPC-1.1].

The namespace defining the SOAP 1.1 elements in Figure 9.22 is http://schemas.xmlsoap.org/soap/envelope/. It is expected that no other version of SOAP will use this namespace name, so the namespace name can also be used to recognize that this is a SOAP 1.1 document (there is no SOAP 1.1 version attribute). The encodingStyle

```
<?xml version="1.0" encoding="UTF-8"?>
<env:Envelope
 xmlns:env="http://schemas.xmlsoap.org/soap/envelope/"
 xmlns:sd="http://www.w3.org/2001/XMLSchema"
 xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
 xmlns:enc="http://schemas.xmlsoap.org/soap/encoding/"
 xmlns:ns0="http://tempuri.org/wsdl"
 xmlns:ns1="http://tempuri.org/types"
 encodingStyle="http://schemas.xmlsoap.org/soap/encoding/">
<env:Body>
 <ns0:double1>
  <ns0:double1 xsi:type="xsd:double">1.0</ns0:double1>
 </ns0:fromDollars>
</env:Body>
</env:Envelope>
```

# FIGURE 9.22 SOAP document sent by client to currency converter web service.