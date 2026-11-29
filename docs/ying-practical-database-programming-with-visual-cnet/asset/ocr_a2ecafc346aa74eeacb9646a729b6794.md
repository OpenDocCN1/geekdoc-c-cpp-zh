```
<faculties>
    <!-- contact -->
    <faculty_name>Patrick Tones</faculty_name>
    <phone type="home">750-555-0144</phone>
    <phone type="work">750-555-0145</phone>
    <office>MTC-319</office>
    <title>Associate Professor</title>
    <email>patrick.college.edu/email</email>
    <!-- contact -->
    <faculty_name>Greg River</faculty_name>
    <office>MTC-330</office>
    <title>Assistant Professor</title>
    <email>greg@college.edu/email</email>
    <!-- contact -->
    <faculty_name>Scott Money</faculty_name>
    <phone type="home">750-555-0134</phone>
    <phone type="mobile">750-555-0177</phone>
    <office>MTC-335</office>
    <title>Professor</title>
    <email>smony@college.edu/email</email>
</faculties>
```

Figure 4.62 Sample code to create an XElement.

The first is common with any other LINQ-enabled data access technology and contributes to a consistent query experience. The last two provide XML-specific query and transform features.

# 4.8.4.1 Standard Query Operators and XML

LINQ to XML fully leverages standard query operators in a consistent manner, exposing collections that implement the IEnumerable interface. We have provided a very detailed discussion about the Standard Query Operators in Sections 4.1.2, 4.1.3, and 4.1.4. Review those sections for details on how to use standard query operators. In this section we will cover two scenarios that occasionally arise when using standard query operators.

First let's create a XElement with multiple elements that can be queried by using a single Select Standard Query Operator. Enter the code shown in Figure 4.62 to create this sample XElement.

In this XElement, the faculty information is directly created under the root <faculties> element rather than under each separate <faculty> elements. In this way, we flatten out our faculty list and make it simple to be queried.

To use the Standard Query Operator Select to perform the LINQ to XML query, you can use a piece of sample code shown in Figure 4.63. Notice that we used an array initializer to create the sequence of children that will be placed directly under the faculties element.

# 4.8.4.2 XML Query Extensions

XML-specific query extensions provide you with the query operations you would expect when working in an XML tree data structure. These XML-specific query extensions are