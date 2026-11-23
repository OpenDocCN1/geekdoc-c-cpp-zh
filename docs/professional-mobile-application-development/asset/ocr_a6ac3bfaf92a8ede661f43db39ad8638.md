With the route in place it is time to change the controller to respond to the format information. Open the DerbyServiceController.cs file and modify it like this:

```
using System.Collections.Generic;
using System.Linq;
using System.Web.Mvc;
using MvcDerbyService.Models;
using MvcDerbyService.Results;

namespace MvcDerbyService.Controllers
{
    public class DerbyServiceController : Controller
    {
        public ActionResult DerbyNames(string format)
        {
            DerbyContext dc = new DerbyContext();
            List<DerbyNames> names = dc.DerbyNames.ToList();
            if (string.Compare(format, "xml") == 0)
            {
                return new XmlResult(names);
            }
            return Json(names, JsonRequestBehavior.AllowGet);
        }
    }
}
```

After building and running the project, navigating to /DerbyService/DerbyNames.xml displays the same document in XML instead of JSON.

This approach of specifying the format in the URL works and provides advantages, for example being able to have anchor links to PDF and comma separated value (CSV) representations, but the HTTP specification has MIME types for content negotiation. Content negotiation enables the client to request the information as well as the format of the information. For example, web browsers request text/html. For correctness and expected behavior the service should return HTML, XML, or JSON depending on what the client requests in the accept header. If the service does not support the requested type, the service should return a 406 error code specifying the valid values for the header, such as HTML, XML, and JSON.

Supporting different request headers will require a new result class. Add an AcceptHeaderResult class in the Results folder. Open the AcceptHeaderResult.cs file and replace the generated file contents with the following code:

```
using System.Web.Mvc;

namespace MvcDerbyService.Results
{
    public class AcceptHeaderResult : ActionResult
    {
        private object payload { get; set; }

        public AcceptHeaderResult(object data)
        {

```