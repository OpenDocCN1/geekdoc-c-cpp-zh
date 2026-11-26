In the previous section, we created a custom data message handler that used hardcoded data and variable definitions. If you look at the documentation for the addtable action, you'll see that the variable definition section is slightly different. SWAT simplifies variable definitions somewhat since the buffer that is sent to CAS is also created by the SWAT client. The only required fields for the variable definitions in the vars parameter are name and type. The required field name specifies the name of the column, and type is the name of the CAS data type. Labels and SAS data formats for the columns can also be specified using the parameters label, format, and formattedlength. The remaining parameters in the addtable action should rarely be used.

# Adding Data Transformers

Sometimes the data that you are accessing needs to be converted to another form before it can be sent to CAS. This situation is common when dealing with dates and times that might be read in as character data, but they should be converted to the proper numeric value for CAS. You could do this step yourself while reading in the data, but there is also a feature in data message handlers that can do it for you “on the fly.” These are called data transformers.

Let’s use our custom data message handler from the previous section to demonstrate transformers. We’re going to add a column to the table called birthdate. The changes in the following code have been emphasized.

```
class MyDMH(dmh.CASDataMsgHandler):
    def __init__(self):
        self.data = [
            ('Alfred', 'M', 14, 69, 112.5, '1987-03-
01'),
            ('Alice', 'F', 13, 56.5, 84, '1988-06-
12'),
            ('Barbara', 'F', 13, 65.3, 98, '1988-12-
13'),
            ('Carol', 'F', 14, 62.8, 102.5, '1987-04-
17'),
            ('Henry', 'M', 14, 63.5, 102.5, '1987-01-
30'),
        ]
vars = [
```