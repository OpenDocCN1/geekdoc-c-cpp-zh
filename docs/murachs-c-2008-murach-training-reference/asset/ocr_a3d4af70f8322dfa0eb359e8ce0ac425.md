# # XML tags, declarations, and comments

Figure 18-2 shows how XML uses tags to structure the data in an XML document. Here, each XML tag begins with the < character and ends with the > character. As a result, the first line in the XML document in this figure contains a complete XML tag. Similarly, the next three lines also contain complete tags. In contrast, the fifth line contains two tags, <Description> and </Description>, with a text value in between.

The first tag in any XML document is an XML declaration. This declaration identifies the document as an XML document and indicates which XML version the document conforms to. In this example, the document conforms to XML version 1.0. In addition, the declaration usually identifies the character set that's being used for the document. In this example, the character set is UTF-8, the most common one used for XML documents in English-speaking countries.

An XML document can also contain comments. These are tags that begin with <!-- and end with -->. Between the tags, you can type anything you want. For instance, the second line in this figure is a comment that indicates what type of data is contained in the XML document. It's often a good idea to include similar comments in your own XML documents.

# # XML elements

Elements are the building blocks of XML. Each element in an XML document represents a single data item and is identified by two tags: a start tag and an end tag. The start tag marks the beginning of the element and provides the element's name. The end tag marks the end of the element and repeats the name, prefixed by a slash. For example, <Description> is the start tag for an element named Description, and </Description> is the corresponding end tag.

It's important to realize that XML does not provide a pre-defined set of element names the way HTML does. Instead, you create your own element names to describe the contents of each element. Since XML names are case-sensitive, <Product> and <product> are not the same.

A complete element consists of the element's start tag, its end tag, and the content between the tags. For example, <Price>$54.50</Price> indicates that the content of the Price element is $54.50. And <Description>Murach's C# 2008 </Description> indicates that the content of the Description element is Murach's C# 2008.

Besides content, elements can contain other elements, known as child elements. This lets you add structure to a parent element. For example, a parent Product element can have child elements that provide details about each product, such as the product's description and price. In this figure, for example, you can see that the start tag, end tag, and values for the Description and Price elements are contained between the start and end tags for the Product element. As a result, Description and Price are children of the Product element, and the Product element is the parent of both the Description and Price elements.