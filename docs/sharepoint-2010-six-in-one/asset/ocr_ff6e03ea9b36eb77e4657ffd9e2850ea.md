You'll want to define three basic things:

+   - The criteria of the list items you want returned in your query, defined in your Where tags
+   - How you want your results sorted, defined in your OrderBy tags
+   - How you want your results grouped, defined in your GroupBy tags

The following snippet shows a simple CAML query that returns all the documents whose content type is Policy Document:

```
<Where>
    <Eq>
        <FieldRef Name='Content Type'/>
        <Value Type='Text'>Policy Document</Value>
    </Eq>
</Where>
```

Inside your Where clause, you can specify multiple criteria that can be met. If all the criteria must be met, you will use the And operator. If either of the criteria must be met, you will use the Or operator.

Your query usually revolves around finding list items that have a particular field value, or a set of column values. You can compare these column values by passing in operators such as “equals,” “greater than,” “less than,” “is null,” “is not null,” “begins with,” “contains,” and the like. These are represented by tags such as <Eq/>, <Gt/>, <Lt/>, <IsNull/>, <IsNotNull/>, <BeginsWith/>, <Contains/>, and so on.

Finally, your comparison operators will be comparing field values and some other value. Field values are represented by the <FieldRef/> tag, similar to what you use when referencing columns in content types.

CAML queries can be nested, which can make them confusing to read. The following example demonstrates the CAML representation of a statement such as “Select all the list items in the site collection where the content type is equal to ‘Policy Document’ and the Created date is more than one year old. Sort the results so the oldest document is first and group the results by the policy number.”

```
<Where>
    <And>
        <Eq>
            <FieldRef Name='Content Type'/>
            <Value Type='Text'>Policy Document</Value>
        </Eq>
        <Gt>
            <FieldRef Name='Created'/>
            <Value Type='DateTime'>
                <Today OffsetDays='-365' />
            </Value>
        </Gt>
    </And>
</Where>
```