![](bbox=[0.09, 0.08, 0.72, 0.21])

FIGURE 13-15

# Looking at WSDL and the Schema for HelloCustomerService

After you made the reference to the HelloCustomer service, it was possible for you to review the WSDL in your new reference. With the Solution Explorer showing all files, you'll see the HelloCustomer1.wsdl within your solution. You can open this file to look at the WSDL, where you will find the following XSD imports:

```
<wsdl:types>
    <xsd:schema targetNamespace="http://www.wrox.com/na/Imports">
    <xsd:import schemaLocation="http://localhost:8000/HelloCustomer?xsd=xsd0"
        namespace="http://www.wrox.com/na/" />
    <xsd:import schemaLocation="http://localhost:8000/HelloCustomer?xsd=xsd1"
        namespace="http://schemas.microsoft.com/2003/10/Serialization/" />
    <xsd:import schemaLocation="http://localhost:8000/HelloCustomer?xsd=xsd2"
        namespace="http://schemas.datacontract.org/2004/07/" />
    <xsd:import schemaLocation="http://localhost:8000/HelloCustomer?xsd=xsd3"
        namespace="http://WcfWithDataContract" />
    </xsd:schema>
</wsdl:types>
```

Code snippet from ProVB_HelloWorldConsumer\Service References\HelloCustomerService\HelloCustomer1.wsdl

http://localhost:8000/HelloCustomer?xsd=xsd2 provides the details about your Customer object. The code from the file HelloCustomer2.xsd, which is part of your reference definition, is shown here:

```
<?xml version="1.0" encoding="utf-8"?>
<xs:schema xmlns:tns="http://schemas.datacontract.org/2004/07/ProVB_WCFWithDataContract" elementFormDefault="qualified"
    targetNamespace="http://schemas.datacontract.org/2004/07/ProVB_WCFWithDataContract"
    xmlns:xs="http://www.w3.org/2001/XMLSchema">
<xs:complexType name="Customer">
    <xs:sequence>
    <xs:element minOccurs="0" name="FirstName" nillable="true" type="xs:string" />
    <xs:element minOccurs="0" name="LastName" nillable="true" type="xs:string" />
    </xs:sequence>
</xs:complexType>
<xs:element name="Customer" nillable="true" type="tns:Customer" />
</xs:schema>
```

Code snippet from ProVB_HelloWorldConsumer\Service References\HelloCustomerService\HelloCustomer2.xsd

This is an XSD description of the Customer object. Making a reference to the WSDL that includes the XSD description of the Customer object causes the auto-generated proxy class (located in the file Reference.vb) to create the following class as part of the proxy (this code follows the Namespace declaration in the downloadable sample):

```
<System.Diagnostics.DebuggerStepThroughAttribute()>, _
    System.CodeDom.Compiler.GeneratedCodeAttribute("System.Runtime.Serialization", _
    "4.0.0.0"), _
    System.Runtime.Serialization.DataContractAttribute(Name:="Customer", _
    System.Runtime.Serialization.DataContractAttribute(Name:="Customer", _
```