# What Is a Template?

A template is a description of the how an ODS object should be rendered on a page. Templates include columns, headers, styles, and formats of data, as well as overall characteristics such as spacing between cells, table borders, cell borders, and background colors. See the section on column and table attributes in the *SAS 9.3 Output Delivery System User's Guide, Second Edition* for a list of what can be controlled from a template.

This chapter concerns itself with three types of templates. In order of emphasis, they are: table templates, graph templates, and style templates. Table templates, for example, contain a description of the columns and headers. There are also descriptions of attributes such as page breaks and cell spacing. Table templates can contain references to ODS styles. In this chapter, when not otherwise stated, the term *template*, by itself, refers to ODS table templates.

Graph templates contain descriptions of how to build a graph out of graphical elements such as line and bar charts, insets, axes, legends, and other graphical elements. Graph templates are written in the Graph Template Language (GTL), which is a topic too advanced to be discussed here. However, it is important to know that ODS Statistical Graphics are also controlled by templates. Should you learn GTL, you can apply the techniques of this chapter to change the appearance of graphs that are stored in the document by modifying its associated GTL template.

Note: An inset, as mentioned in the previous paragraph, is a text box inside a plot that contains summary information about the data being plotted. Display 11.1 shows an example. To learn more about the elements of Graphics Templates consult Warren Kuhfeld's book, *Statistical Graphics in SAS: An Introduction to the Graph Template Language and the Statistical Graphics Procedures*, as well as the *SAS 9.3 Graph Template Language: User's Guide*.

Display 11.1: Examples of Insets

![](bbox=[0.02, 0.58, 0.67, 0.86])