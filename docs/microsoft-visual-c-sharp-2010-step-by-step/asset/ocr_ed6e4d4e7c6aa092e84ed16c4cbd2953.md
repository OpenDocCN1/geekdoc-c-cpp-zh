XML (sometimes referred to as “Plain Old XML” or POX) and JavaScript Object Notation (or JSON). If the Northwind Traders organization chooses to use POX, the result returned by querying the URL shown earlier might be something like this:

```
<Employee>
  <EmployeeID>
    7
  </EmployeeID>
  <LastName>
    King
  </LastName>
  <FirstName>
    Robert
  </FirstName>
  <Title>
    Sales Representative
  </Title>
</Employee>
```

The key to designing a REST-based solution is to understand how to divide a business model into a set of resources. In some cases, such as employees, this might be straightforward, but in other situations this might be more of a challenge.

The REST model relies on the application that accesses the data sending the appropriate HTTP verb as part of the request used to access the data. For example, the simple request shown previously should send an HTTP GET request to the Web service. HTTP supports other verbs as well, such as POST, PUT, and DELETE, which you can use to create, modify, and remove resources, respectively. Using the REST model, you can exploit these verbs and build Web services that can update data.

In contrast to SOAP, the messages sent and received by using the REST model tend to be much more compact. This is primarily because REST does not provide the same routing, policy, or security facilities provided by the WS-* specifications, and you have to rely on the underlying infrastructure provided by the Web server to protect REST Web services. However, this minimalist approach means that a REST Web service is usually much more efficient than the equivalent SOAP Web service when transmitting and receiving messages.

# Building Web Services

Using WCF, you can build Web services that follow the REST or SOAP models. However, the SOAP mechanism is the more straightforward of the two schemes to implement by using WCF, so you will concentrate on this model for the initial exercises in this chapter. Later in this chapter, you will see how to build a REST Web service.