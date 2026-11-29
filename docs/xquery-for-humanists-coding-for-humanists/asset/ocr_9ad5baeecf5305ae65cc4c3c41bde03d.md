```
```
let $all-rows := ($header-row, $body-rows)
return
local:rows-to-csv($all-rows)
```
```

This will yield our data in the CSV structure identical to the original above. If we were generating CSV from less tabular data, we would certainly need to adapt the code in our query body for supplying the data for each row. If we found ourselves changing the value of the `$cell-separator` variable to supply CSV to different applications that require different delimiters (like tabs) or that have different rules for escaping delimiters, we could add an argument to our `local:rows-to-csv()` function to pass in the `$cell-separator` value and escape it correctly without "hard-coding" these values in the function.
Should you need to set your processor's serialization options to ensure the CSV is properly generated, add this to your query:

```
```
declare namespace output=
"http://www.w3.org/2010/xslt-xquery-serialization";
declare option output:method "text";
declare option output:media-type "text/csv";
```
```

While parsing CSVs in all their variations is not trivial, we've demonstrated the possibility of writing a basic CSV parser in XQuery. Creating proper CSV files is easier, but this requires customizing our CSV generator to "map" our data structure into CSV's tabular form. We hope that an EXPath standard will emerge to simplify reading and writing CSV across platforms, but, in the meantime, XQuery gives us tools to cope.

# ## 12.3 XQuery and XSLT

In this final subsection, we'll swing around to interoperating with XSLT. It's very common to use XQuery and XSLT together, passing XML documents from one to the other. When working with XML, when is it better to work with XQuery and when should you use XSLT?