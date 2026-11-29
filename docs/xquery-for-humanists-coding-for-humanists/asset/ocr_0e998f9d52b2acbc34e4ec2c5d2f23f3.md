# Chapter 5

+   1. See www.w3.org/TR/xquery-3/#id-query-prolog.
+   2. See www.w3.org/TR/xquery-3/#id-version-declaration.
+   3. Do not worry if you try this URL in your browser and the browser returns a 404 error. As a URI, it must only provide a unique identifier; it is not required to point to a web page at that address.
+   4. There is one more kind of namespace declaration that we do not cover in this book, a default function namespace declaration. It is seldom invoked. See www.w3.org/TR/xquery-31/#id-default-namespace.
+   5. See www.w3.org/TR/xquery-31/#doc-query31-EQName.
+   6. See www.w3.org/TR/xpath-31/#id-general-comparisons.
+   7. See www.w3.org/TR/xpath-31/#id-node-comparisons.
+   8. See the rules for effective boolean values at www.w3.org/TR/xquery-31/#dt-ebv.
+   9. NaN stands for “Not a Number,” i.e., an undefined numeric value.
+   10. Actually, this is no longer true for BaseX 9.1 and later, which allows you to write if expressions without else clauses. In that case, if the effective boolean value of the if expression evaluates to false, then an empty sequence will be returned. See http://docs.basex.org/wiki/XQuery_Extensions/#Without_Else for details. Since this is not standard XQuery, we do not use this shorthand in our volume and recommend that you also avoid it to keep your code portable across implementations.

# Chapter 6

+   1. See www.w3.org/TR/xpath-functions-31.
+   2. See www.xqueryfunctions.com.
+   3. See www.saxonica.com/html/documentation/functions: the links to fn, math, map, and array function namespaces are the four standard namespaces defined in XQuery 3.1.
+   4. See www.w3.org/TR/xpath-functions-31/#func-substring or https://saxonica.com/html/documentation/functions/fn/substring-before.html.
+   5. See https://xpqx.org. The closely related EXQuery community hosts specifications for expansions of the XQuery language, most notably, RESTXQ, discussed in chapter thirteen. See www.exquery.org.
+   6. The local function namespace prefix is pre-defined in XQuery and reserved for the namespace URI. See www.w3.org/2005/xquery-local-functions.
+   7. See www.xqueryfunctions.com.
+   8. See www.w3.org/TR/xquery-31/#id-file-extensions.
+   9. An example is the model-view-controller (MVC) pattern, which is used for building maintainable web applications.