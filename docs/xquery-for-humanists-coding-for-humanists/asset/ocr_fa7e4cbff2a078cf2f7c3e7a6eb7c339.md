```
};
(:~
: This function reads in and parses a CSV file. It
: splits the file into
: rows, assuming the first line contains column
headers.
It returns a
: "csv" element containing "row" elements, with child
cells named using
:
: @param $uri The location of the CSV file
: @return An XML representation of the parsed CSV file
:)
declare function local:csv-to-xml($uri as xs:string) as
element(csv) {
let $lines := fn:unparsed-text-lines($uri)
let $header-row := fn:head($lines)
let $body-rows := fn:tail($lines)
(: Replace space with underscore to ensure valid QName
for column element :)
let $column-names := local:parse-row($header-row) !
replace(., " ", "_")
return
element csv {
for $row in $body-rows
let $cells := local:parse-row($row)
return
element row {
for $cell at $n in $cells
let $column-name := $column-names[$n]
return element { $column-name } { $cell }
}
}
};
```