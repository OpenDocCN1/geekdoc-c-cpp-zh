```
Download webServices/BloggerGateway.cs

public void PublishAsDraft(Todo todo, string token)
{
    string xml = string.Format(
        @"<entry xmlns='http://www.w3.org/2005/Atom'>
        <title type='text'>{0}</title>
        <content type='xhtml'>
        <div xmlns='http://www.w3.org/1999/xhtml'>
        <content>
        </content>
        <app:control xmlns:app='http://purl.org/atom/app#'>
        <app:draft>yes</app:draft>
        </app:control>
        </entry>", todo.Title);

    string blogFeedUri = "http://www.blogger.com/feeds/" +
        blogId + "/posts/default";

    var response =
        WebServiceUtil.SendWebRequestWithAuthToken(blogFeedUri, xml,
            "application/atom+xml", token);

    if (response.StatusCode != HttpStatusCode.Created)
        throw new WebException(response.StatusCode.ToString());
}
```

Publishing to the Google service is similar to how we constructed an XML document for our own service in the previous section. In this case, Google is expecting an XML document with the root element entry. The entire Blogger specification for this XML is documented online.⁵

To make the XML more readable, it’s been included in a formatted string. We substitute in the title of the blog entry with the Todo Title. We then pass in the unique URL for the blog feed, along with the security token Google gave us. Finally, we’ll check that the response we received was CREATED (HTTP 201), or else we throw a WebException along with the HttpStatusCode to indicate something went wrong.

Because we’re sending a different kind of web request, we need a new method on WebServiceUtil that will send the token we received from Google along with the request:

```
Download webServices/WebServiceUtil.cs

public static HttpWebResponse SendWebRequestWithAuthToken(
    string uri, string parameters, string contentType, string token,
```

5. http://code.google.com/apis/blogger/docs/2.0/developers_guide_protocol.html