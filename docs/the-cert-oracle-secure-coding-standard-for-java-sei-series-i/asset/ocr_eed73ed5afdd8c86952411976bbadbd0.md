```
<xs:complexType>
  <xs:sequence>
    <xs:element name="description" type="xs:string"/>
    <xs:element name="price" type="xs:decimal"/>
    <xs:element name="quantity" type="xs:integer"/>
  </xs:sequence>
</xs:complexType>
</xs:element>
</xs:schema>
```

The schema is available as the file schema.xsd. This compliant solution employs this schema to prevent XML injection from succeeding. It also relies on the CustomResolver class to prevent XXE attacks. This class, as well as XXE attacks, are described in the subsequent code examples.

```
private void createXMLStream(BufferedOutputStream outStream,
                                 String quantity) throws IOException {
  String xmlString;
  xmlString = "<item>\n<description>Widget</description>\n" +
              "<price>500.0/<price>\n" +
              "<quantity>" + quantity + "</quantity>\n</item>";
  InputSource xmlStream = new InputSource(
      new StringReader(xmlString)
  );
}
// Build a validating SAX parser using our schema
SchemaFactory sf
    = SchemaFactory.newInstance(XMLConstants.W3C_XML_SCHEMA_NS_URI);
DefaultHandler defHandler = new DefaultHandler() {
  public void warning(SAXParseException s)
      throws SAXException { throw s; }
  public void error(SAXParseException s)
      throws SAXException { throw s; }
  public void fatalError(SAXParseException s)
      throws SAXException { throw s; }
};
StreamSource ss = new StreamSource(new File("schema.xsd"));
try {
  Schema schema = sf.newSchema(ss);
  SAXParserFactory spf = SAXParserFactory.newInstance();
  spf.setSchema(schema);
  SAXParser saxParser = spf.newSAXParser();
  // To set the custom entity resolver,
  // an XML reader needs to be created
  XMLReader reader = saxParser.getXMLReader();
  reader.setEntityResolver(new CustomResolver());
  saxParser.parse(xmlStream, defHandler);
}
```