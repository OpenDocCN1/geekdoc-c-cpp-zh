easily installable packages is the XPath Packaging System. EXPath packages have the file extension .xar. See http://expath.org/spec/pkg for the specification, and check your XQuery processor's documentation to find out about support of this format and ways to browse available packages.

3. You may find that your XQuery processor is capable of calling functions from another language. We won't cover those techniques here, but you should look at your XQuery processor's documentation if you are planning to write a library that requires direct interaction with another language.

4. Hence the name of the style of asynchronous communication, AJAX or Asynchronous JavaScript and XML.

5. JSON is now a standard maintained by ECMA; see https://ecma-international.org/publications/files/ECMA-ST/ECMA-404.pdf.

6. There are some differences between JSON objects and XQuery maps. In JSON objects, keys must be strings, whereas XQuery allows keys to be integers or other types of data. You should be cautious about the looser restrictions in XQuery if you plan to interoperate with JavaScript. Also, whereas XQuery maps and arrays happily store values of any datatype from XDM, including XML nodes and functions, JSON does not natively support many XDM datatypes. So, for example, XML nodes will be serialized into a JSON string.

7. In JSON, only quotation marks, back slashes, and certain control sequences need to be escaped. It is also optional to escape forward slashes, so you might sometimes come across JSON strings with escaped forward slashes in URLs.

8. See www.w3.org/TR/xpath-functions-31/#func-json-doc.

9. See https://en.wikipedia.org/wiki/Unix_time.

10. For the full list of constructor functions, see www.w3.org/TR/xpath-functions-31/#constructor-functions-for-xsd-types.

11. See www.w3.org/TR/xpath-functions-31/#formatting-dates-and-times.

12. We thank Gunther Rademacher for making this suggestion; see https://twitter.com/_Gunther_/status/770338857984327680.

13. As the number of italicized terms in this paragraph suggests, serialization is so important in XQuery and XSLT that has its very own specification: XQuery and XSLT Serialization 3.1, published at www.w3.org/TR/xslt-xquery-serialization-31. This specification lists all of the various serialization methods and accompanying options. To sum up, the primary serialization methods are XML, HTML, JSON, text, and “adaptive”—which is a native representation of the full range of XDM item types. The indent options let you specify whether results should be reformatted or “pretty-printed”—which adds additional spaces and returns—to improve the readability of your results. In a web context, using the media-type option can even help your XQuery tell your visitors’ web browsers whether to display your results as raw XML or render the results as HTML.