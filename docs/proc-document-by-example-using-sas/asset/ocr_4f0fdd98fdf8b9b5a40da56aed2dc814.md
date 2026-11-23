# Discussion of Template Code

A technically detailed and accurate description of the entire template would be rather lengthy. See the references for details about many of these keywords. In particular, you can find more details in Kevin D. Smith’s SAS Global Forum paper “PROC TEMPLATE Tables from Scratch,” SGF Paper 221-2007. Output Delivery System: The Basics and Beyond covers this material in Chapter 10, “Creating Custom Reports from the DATA Step.” See the discussion there on “Creating a Custom Table Template with a DATA Step.”

The emphasis in this chapter is on reading the templates and making some of the easier cosmetic changes. Don’t forget that the Document facility makes learning all phases of ODS easier. You can save your output now and replay with default templates, then replay it again once you’ve learned more sophisticated techniques.

The most important line in the top section of Output 11.1 is the COLUMN statement. The COLUMN statement lists the variables that the template system expects to see in the table. Further down in the template are the DEFINE COLUMN statements, which contain attributes for the column. Attributes are statements that dictate how the column will appear. The first such section defines the attributes for the observation number column. This is followed by the definitions of most columns defined in the COLUMN statement. It is not necessary to have a definition for each column, but most templates do.

Although this brief introduction to templates is not intended as a substitute for a thorough discussion of the topic, the idea of generic columns is important enough to merit a brief mention. Columns in templates can be defined as generic. A generic column can store the values of many variables. By contrast, a non-generic column would print only a data table’s column if it had the exact same name as the template column. SQL provides two generic columns—one for character variables and one for numeric. The template’s internal code figures out which data goes in which generic column.

The template concludes by providing some attributes for the template as a whole. Changing these attributes often provides useful “quick-fix” template changes.

Many of the lines of the table template definition operate by turning on or off some feature of the output, such as:

| Newpage | Wrap_space |
|---|---|
| Underline | Data_format_override |

Other lines are responsible for setting parameters, such as:

| Format=6.0 | Header=T |
|---|---|

Now that you have template code in a file, and a basic idea of where to affect changes, the next step is to actually edit the file. To maintain focus on the template changing process, this chapter sticks to fairly innocuous changes. The next change is to remove the automatic page break before each table.