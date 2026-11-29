```
<latitude xsi:type="xsd:decimal">40.28</latitude>
<longitude xsi:type="xsd:decimal">-79.49</longitude>
```

Even though the WSDL document specified that within an instance document the content of `latitude` and `longitude` elements should be string representations of data belonging to the built-in type `decimal`, the SOAP instance document itself contains this information explicitly as well. Note that the `xsd` prefix must be associated with the XML Schema document namespace so that the reference to `decimal` can be resolved. Actually, the type specified in an instance document does not need to exactly match the type specified in the schema. For instance, a type that is a restriction of the associated schema type can be specified in the instance. You should refer to [W3C-XML-SCHEMA-STRUCT-1.0] for details on the `type` XML Schema instance attribute.

Finally, the `schemaLocation` attribute can be used within an instance document to specify a URL for the XML schema that defines the instance vocabulary. For instance, we have seen this attribute used in deployment descriptors (e.g., Figure 8.6) to specify a URL for the location of the XML Schema document that defines the Java Servlet 2.4 deployment descriptor vocabulary. This is analogous to including a `DOCTYPE` element in an XML document for which a DTD is used to define the document vocabulary.

# 9.6 Communicating Object Data: SOAP

We are finally ready to look more closely at the lowest level of the hierarchy of technologies defining web services. SOAP “SOAP” was originally an acronym standing for “Simple Object Access Protocol,” but the current W3C Recommendation [W3C-SOAP-FRAMEWORK-1.2] treats it as a name rather than an acronym (because SOAP is now considered to be much more than a protocol for accessing objects). In any case, SOAP is an XML vocabulary that can be used to communicate data, and in particular was originally designed for communicating structured data that might typically be found in object-oriented programs.

# 9.6.1 SOAP Elements

The element structure defined by SOAP 1.1 (the version most widely used at the time of this writing and that is supported by JAX-RPC 1.1) is extremely simple. The document root element is `Envelope`, which has an optional `Header` element followed by a required `Body` element, which may contain an optional `Fault` element that in turn has several elements (such as `faultcode` and `faultstring`) defined as its content. Elements in other namespaces may appear anywhere within the `Header` and `Body` elements and may appear after the `Body` element within `Envelope`.

The primary data of a SOAP document—which for a web service would be the operation name and parameter values from the client and the return value from the server—are contained in the `Body` element. The header element provides a mechanism for passing supporting information, for example, it could be used in place of the HTTP cookie mechanism to communicate a session ID. The `Fault` element can be used to communicate error or status information. We’ll focus on the `Body` element in this section; details on all of the SOAP 1.1 elements are provided in a technical report published as a W3C Note [W3C-SOAP-1.1].