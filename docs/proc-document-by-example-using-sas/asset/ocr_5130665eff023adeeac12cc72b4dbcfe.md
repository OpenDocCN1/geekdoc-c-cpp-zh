| Path | Type | Size in Bytes | Created | |
|---|---|---|---|---|
| \Univariate#1 | Dir | | 05MAY2012:18:16:24 | 05MA |
| \Univariate#1\ByGroup#1 | Dir | | 05MAY2012:18:16:24 | 05MA |
| \Univariate#1\ByGroup#1\Height#1 | Dir | | 05MAY2012:18:16:24 | 05MA |
| \Univariate#1\ByGroup#1\Height#1\Moments#1 | Table | 619 | 05MAY2012:18:16:24 | 05MA |
| \Univariate#1\ByGroup#1\Height#1\BasicMeasures#1 | Table | 526 | 05MAY2012:18:16:24 | 05MA |
| \Univariate#1\ByGroup#1\Height#1... | Table | 578 | 05MAY2012:18:16:24 | 05MA |

As a final demonstration of customizing the LIST statement's output, program 11.18 demonstrates how to create document listings similar to those in Output 11.4.

# Program 11.18: Highlighting a Column in Document Listing

```
Proc template;
edit base.document.props;
define created;
print=off; /* repeat for all other columns to be turned off */
end
define template;
style = data {
    color = black
    background=lightgrey
    font_weight=bold
};
end;
end; /* of edit */
run;
```