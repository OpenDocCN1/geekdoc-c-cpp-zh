Now that authentication is working, we can work on getting a list of Todos back in the form of XML.

# # Listing Models as XML

In the next test, we'll need to create two requests, one for authentication and one to call a list of Todos via the Index() action. The goal is to return an XML document instead of an HTML representation of the Todos. Although this is written as a test, this code will look similar to what other developers (if using .NET) will use to access this service.

```
[Test]
public void Should_Get_List_Of_Todos_As_XML()
{
    var authenticateResponse =
        WebServiceUtil.AuthenticateWithForms("jonathan", "password",
            "http://localhost:1901/Account/LogOn");

    var responseWithXML =
        WebServiceUtil.SendWebRequest("http://localhost:1901/Todo/",
            string.Empty, "text/xml", authenticateResponse.Cookies[0]);

    var xmlReader = XmlReader.Create(
        responseWithXml.GetResponseStream());

    XDocument todoDoc = XDocument.Load(xmlReader);

    Assert.AreEqual("ArrayOfTodo", todoDoc.Root.Name.ToString());
    Assert.AreEqual("Todo",
        todoDoc.Root.Elements("Todo").First().Name.ToString());
    Assert.AreEqual("Title", todoDoc.Root.Elements("Todo").
        Elements("Title").First().Name.ToString());
    Assert.AreEqual("Id", todoDoc.Root.Elements("Todo").
        Elements("Id").First().Name.ToString());
}
```

First we obtain a cookie by authenticating on line 6. Then, once we have the token, we can pass it along to the second request on line 10. We then have to set the request header to be text/xml so our controller's action realizes this is a web service request.

From this request, we'll expect an XML document that has a root node of list-todo and contains two todo elements. Each of these elements will have a title and id.