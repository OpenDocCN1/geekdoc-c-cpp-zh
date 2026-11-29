
- 3. See www.w3.org/TR/REC-xml/#sec-origin-goals.

- 4. Ibid.

- 5. See https://ecma-international.org/publications/standards/Ecma-376.htm. This standard was approved in 2006.

- 6. However, there is no guarantee that adopting XML will produce documents that are easy to read. If you have explored an Office Open XML document with an XML editor, you have seen what we mean. Office Open XML is, however, an extreme case. The designers of Office Open XML had the unenviable challenge of porting a complex standard from binary to XML. In most cases, marking up documents in XML will indeed promote their readability, interpretability, and interoperability. This is especially true when using certain standard vocabularies to mark-up and validate your documents.

- 7. See www.w3.org/TR/REC-xml/#sec-origin-goals.

- 8. David Lee, “Fat Markup: Trimming the Fat Markup Myth One Calorie at a Time,” in Proceedings of Balisage: The Markup Conference 2013, Balisage Series on Markup Technologies, 10 (2013), www.balisage.net/Proceedings/vol10/html/Lee01/BalisageVol10-Lee01.html. Paper presented at Balisage: The Markup Conference, 2013, in Montréal, Canada, August 6–9, 2013.

- 9. See www.w3.org/TR/xmlschema11-1.

- 10. See www.w3.org/TR/xmlschema11-2.

- 11. Darrel Ince, “Serialization,” A Dictionary of the Internet (Oxford: Oxford University Press, 2013), https://doi.org/10.1093/acref/9780191744150.001.0001.

- 12. Joseph A. Dane, What Is a Book? The Study of Early Printed Books (Notre Dame: University of Notre Dame Press, 2012), 8.

- 13. See www.w3.org/TR/xml-infoset.

- 14. Jaakko Kangasharju and Satu Tarkoma, “Benefits of Alternate XML Serialization Formats in Scientific Computing,” in Proceedings of the 2007 Workshop on Service-Oriented Computing Performance: Aspects, Issues, and Approaches (New York: ACM, 2007), 23–30, https://doi.org/10.1145/1272457.1272461.

- 15. See www.w3.org/TR/xhtml1/dtds.html#114572457-1272461.

- 16. See www.w3.org/TR/xpath-datamodel-3/#dates-and-times.

- 17. See www.w3.org/TR/xpath-datamodel-31.

- 18. Liam R. E. Quin, “Automatic XML Namespaces,” in Proceedings of Balisage: The Markup Conference 2009, Balisage Series on Markup Technologies, 3 (2009), www.balisage.net/Proceedings/vol3/html/Quin01/BalisageVol3-Quin01.html. Paper presented at Balisage: The Markup Conference, 2009, Montréal, Canada, August 11–14, 2009.

- 19. See https://loc.gov/standards/mets.

- 20. See https://jclark.com/xml/xmlns.htm.

- 20. For the full definition of URI, see the “Uniform Resource Identifier (URI): Generic Syntax” protocol, https://www.rfc-editor.org/rfc/rfc3986.txt.

- 21. Don't try to use xmlns for any other namespace-related purpose. Like the xml namespace prefix, xmlns is reserved in XML for this purpose, meaning you can't redefine it to mean anything else.

- 22. In explaining the wildcard operator, we inaugurate a convention we make use of throughout the book: when we introduce a symbol, we spell out its name, and then show the symbol itself within parentheses.

- 23. Omitted from this quote is the parenthetical description following "space characters": #x20. This is the Unicode hex character code for the space character. See www.w3.org/TR/REC-xml/#charsets.

- 24. See www.w3.org/TR/xquery-31/#dt-boundary-whitespace.

- 25. See https://wiki.tei-c.org/index.php/XML_Whitespace#4xml:space.

## Chapter 4

- 1. See www.w3.org/TR/xpath-31/#id-introduction.

- 2. The full list appears in the XPath 3.1 specification. See www.w3.org/TR/xpath-31/#node-tests.

- 3. See www.w3.org/TR/xpath-functions-31.

- 4. XQuery functions are rooted in the concept of algebraic functions. Remember learning functions like this in school? f(x) = x². It is usually read as "f of x equals x squared," and means that we have a function, "f," that takes an argument, "x," and returns the square of that value. If this rings a bell, then this metaphor may well help you understand XQuery functions. XQuery functions do more than math but are so rooted in this pattern that XQuery is called a functional language. We will discuss this in depth in chapter eight.

- 5. Only a small number of functions besides fn:string() and fn:data() allow you to omit an argument and take the context item . as the parameter: fn:document-uri(), fn:generate-id(), fn:has-children(), fn:local-name(), fn:name(), fn:nilled(), and fn:node-name().

- 6. Recall from chapter three that in XML and XQuery, you need to escape the ampersand by substituting &amp; such as for the ampersand in "Texas A&M."

- 7. See www.w3.org/TR/xpath-functions-31/#func-contains.

- 8. See www.w3.org/TR/xmlschema-2.

- 9. Again, as defined in the XML Schema Datatypes specification.

- 10. See www.w3.org/TR/xpath-functions-31/#func-string-length.

- 11. See www.w3.org/TR/xpath-functions-31/#func-replace.

- 12. Technically, the second argument, $pattern, is a regular expression, rather than a literal string; we will explore the topic of regular expressions in greater detail in chapters eight and ten.

## Chapter 5

- 1. See www.w3.org/TR/xquery-3/#id-query-prolog.

- 2. See www.w3.org/TR/xquery-3/#id-version-declaration.

- 3. Do not worry if you try this URL in your browser and the browser returns a 404 error. As a URI, it must only provide a unique identifier; it is not required to point to a web page at that address.

- 4. There is one more kind of namespace declaration that we do not cover in this book, a default function namespace declaration. It is seldom invoked. See www.w3.org/TR/xquery-31/#id-default-namespace.

- 5. See www.w3.org/TR/xquery-31/#doc-query31-EQName.

- 6. See www.w3.org/TR/xpath-31/#id-general-comparisons.

- 7. See www.w3.org/TR/xpath-31/#id-node-comparisons.

- 8. See the rules for effective boolean values at www.w3.org/TR/xquery-31/#dt-ebv.

- 9. NaN stands for “Not a Number,” i.e., an undefined numeric value.

- 10. Actually, this is no longer true for BaseX 9.1 and later, which allows you to write if expressions without else clauses. In that case, if the effective boolean value of the if expression evaluates to false, then an empty sequence will be returned. See http://docs.basex.org/wiki/XQuery_Extensions/#Without_Else for details. Since this is not standard XQuery, we do not use this shorthand in our volume and recommend that you also avoid it to keep your code portable across implementations.

## Chapter 6

- 1. See www.w3.org/TR/xpath-functions-31.

- 2. See www.xqueryfunctions.com.

- 3. See www.saxonica.com/html/documentation/functions: the links to fn, math, map, and array function namespaces are the four standard namespaces defined in XQuery 3.1.

- 4. See www.w3.org/TR/xpath-functions-31/#func-substring or https://saxonica.com/html/documentation/functions/fn/substring-before.html.

- 5. See https://xpqx.org. The closely related EXQuery community hosts specifications for expansions of the XQuery language, most notably, RESTXQ, discussed in chapter thirteen. See www.exquery.org.

- 6. The local function namespace prefix is pre-defined in XQuery and reserved for the namespace URI. See www.w3.org/2005/xquery-local-functions.

- 7. See www.xqueryfunctions.com.

- 8. See www.w3.org/TR/xquery-31/#id-file-extensions.

- 9. An example is the model-view-controller (MVC) pattern, which is used for building maintainable web applications.

## Chapter 7

- 1. No other functions have this signature. It is a legacy of the first version of XPath and has endured because of legacy and compatibility concerns. See www.w3.org/TR/xpath-functions-31/#func-concat.

- 2. If you’re interested in learning more about the semantic web, we recommend Dean Allemang and James Hendler, Semantic Web for the Working Ontologist: Effective Modeling in RDF and OWL, 2nd ed. (New York: Morgan Kaufmann, 2011).

- 3. See www.w3.org/TR/xquery-31/#id-maps.

- 4. For the rules on which characters would require this, see www.w3.org/TR/xquery-31/#id-lookup.

- 5. This non-flattening, nestable aspect of arrays makes them much more similar to data structures used in other computer languages, so programmers who already know other languages may find XQuery arrays much more familiar than sequences. In fact, arrays were added to XQuery specifically to handle data structures like JSON, which could not be expressed using sequences. See chapter twelve for more information about JSON.

- 6. See www.w3.org/TR/xquery-31/#id-arrays.

- 7. We would need to introduce additional syntax or rely on the order of items in the syntax.

- 8. See www.w3.org/TR/xpath-functions-31/#maps-and-arrays.

- 9. For the full list of functions that apply to maps, see www.w3.org/TR/xpath-functions-31/#map-functions.

- 10. For the full list of functions that apply to arrays, see www.w3.org/TR/xpath-functions-31/#array-functions.

- 11. See www.w3.org/TR/xquery-31/#id-flwor-expressions.

- 12. See https://books.google.com/ngrams.

- 13. Why did we use the term tokens instead of words this time? Because the fn:tokenize() function didn’t actually split this sentence into words. The function left the (non-word) exclamation mark on the final token, day!, and stripping punctuation from the words would require further processing that we have not performed.

- 14. In case you are wondering, closing the window on our position in the tuple stream is two tuples greater than the starting position creates a three-tuple window, consisting of the starting-position tuple, the next tuple, and the ending-position tuple, hence precisely the window we need for identifying trigrams.

- 15. The section on windows in the XQuery 3.1 Recommendation has many other illustrative use cases for tumbling and sliding windows. For example, see www.w3.org/TR/xquery-31/#id-tumbling-windows and www.w3.org/TR/xquery-31/#id-sliding-windows.
