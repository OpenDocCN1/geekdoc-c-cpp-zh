# A Categories page when C# is used to consume the Web API service

![](bbox=[0.15, 0.11, 0.81, 0.38])

# The code-behind file for the page

```
using System.Net;
using System.IO;
using System.Data;

public partial class ServerSide : System.Web.UI.Page
{
    protected void Page_Load(object sender, EventArgs e)
    {
        //configure web request object
        string url = "http://localhost:63002/api/categories/";
        HttpWebRequest request = (HttpWebRequest)WebRequest.Create(url);
        request.Method = "GET";
        request.ContentType = "text/xml; encoding='utf-8'";

        //send request, get xml response and convert to stream
        WebResponse response = request.GetResponse();
        Stream stream = response.GetResponseStream();

        //read stream into a dataset
        DataSet ds = new DataSet();
        ds.ReadXml(stream);

        //bind data set to gridview
        grdCategories.DataSource = ds.Tables[0];
        grdCategories.DataBind();
    }
}
```

# Description

+   • When you consume a Web API service with C#, normal HTTP requests are made, unless you use the ASP.NET Ajax controls presented in chapter 22.