# A class that works with an XML document

```
using namespace System;
using namespace System::Xml;
using namespace System::Collections::Generic;

public ref class ProductDB
{
    private: static String^ path = "C:\\C++ 2008\\Files\\Products.xml";

    public: static List<Product^>^ GetProducts()
    {
        // create the list
        List<Product^>^ products = gcnew List<Product^>();

        // create the XmlReaderSettings object
        XmlReaderSettings^ settings = gcnew XmlReaderSettings();
        settings->IgnoreWhitespace = true;
        settings->IgnoreComments = true;

        // create the XmlReader object
        XmlReader^ xmlIn = XmlReader::Create(path, settings);

        // read past all nodes to the first Product node
        if (xmlIn->ReadToDescendant("Product"))
        {
            // create one Product object for each Product node
            do
            {
                Product^ product = gcnew Product();
                product->Code = xmlIn["Code"];
                xmlIn->ReadStartElement("Product");
                product->Description = xmlIn->ReadElementContentAsString();
                product->Price = xmlIn->ReadElementContentAsDouble();
                products->Add(product);
            }
            while (xmlIn->ReadToNextSibling("Product"));
        }

        // close the XmlReader object
        xmlIn->Close();

        return products;
    }
}
```