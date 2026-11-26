to store the name of a weekday, such as Tuesday, in a list. However, imagine that you have a list within the site where you also want a column called Day of Week, but in this case, you want to store a numerical value from 1 to 7, which represents which day of the week something takes place. You want to deploy both columns to your site collection; however, you can’t have two columns with the same name but different types. In such a scenario, it’s possible to create one column with an internal name of DayOfWeekText and another with an internal name of DayOfWeekNumber, while giving both of them a display name of Day of Week.

> If you create a column with an internal name that includes spaces, such as Column Name, SharePoint will automatically convert those spaces to hexadecimal format, which means a non-breaking space will be converted to the text _x0020_. Once this happens, you will always need to refer to your column using the hexadecimal notation, which means you would need to refer to your column title Column Name with an internal name of Column_x0020_Name. To avoid this scenario, simply create your column with an internal name that doesn’t include spaces, and give your column a display name that includes spaces. When creating columns via the browser, you can do the same thing by creating your column the first time without spaces, (which generates an internal name without spaces), and modifying the column name to include spaces (which will modify the display name of the column).

Listing 8-6 shows an example of several Field elements.

# LISTING 8-6: Fields.xml

```
<Elements xmlns="http://schemas.microsoft.com/sharepoint/*">
<Field ID="{C65F47C9-4358-48ae-B0B3-79E8F5EEC0FA}"
Name="PublicationHeadline"
DisplayName="Publication Headline"
Group="My Custom Columns"
Type="Text"/>
<Default>Quarterly News</Default>
</Field>
<Field
ID="{F792E8FA-1464-4cec-BA66-75DC784DC132}"
Name="DisplayOnHomepage"
DisplayName="Display on Homepage"
Group="My Custom Columns"
Type="Boolean"/>
<Field
ID="{4BEC2FC9-51D0-4f11-B99F-2D0135F9AE9C}"
Name="PublicationNumber"
DisplayName="Publication Number"
Group="My Custom Columns"
Type="Number"
Min="0"
Decimals="0"/>
```