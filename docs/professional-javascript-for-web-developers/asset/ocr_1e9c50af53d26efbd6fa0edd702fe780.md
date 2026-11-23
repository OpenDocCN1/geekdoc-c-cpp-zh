This code outputs the number of nodes that match "employee/name" (which is 2). If you try using this method without one of the special XPath functions, numberValue is equal to NaN.

For the string type, the evaluate() method finds the first node matching the XPath expression, and then returns the value of the first child node, assuming the first child node is a text node. If not, the result is an empty string. Here is an example:

![](bbox=[0.05, 0.225, 0.1, 0.275])

```
var result = xmldom.evaluate("employee/name", xmldom.documentElement, null,
                                 XPathResult.STRING_TYPE, null);
alert(result.stringValue);
```

DomXPathExample06.htm

In this example, the code outputs the string contained in the first text node under the first element matching "element/name".

# Default Type Results

All XPath expressions automatically map to a specific result type. Setting the specific result type limits the output of the expression. You can, however, use the XPathResult.ANY_TYPE constant to allow the automatic result type to be returned. Typically, the result type ends up as a Boolean value, a number value, a string value, or an unordered node iterator. To determine which result type has been returned, use the resultType property on the evaluation result, as shown in this example:

```
var result = xmldom.evaluate("employee/name", xmldom.documentElement, null,
                                 XPathResult.ANY_TYPE, null);

if (result == null) {
    switch(result.resultType) {
        case XPathResult.STRING_TYPE:
            //handle string type
            break;

        case XPathResult.NUMBER_TYPE:
            //handle number type
            break;

        case XPathResult.BOOLEAN_TYPE:
            //handle boolean type
            break;

        case XPathResult.UNORDERED_NODE_ITERATOR_TYPE:
            //handle unordered node iterator type
            break;

        default:
            //handle other possible result types
    }
}
```

Using the XPathResult.ANY_TYPE constant allows more natural use of XPath but may also require extra processing code after the result is returned.