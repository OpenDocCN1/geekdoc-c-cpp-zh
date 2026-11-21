
![](img/2f7f6d57daf7bad0a388e880ce82d059_339_0.png)

Figure 17.5 : Sequential workflow with conditions

## (I) How do you handle exceptions in workflow?

Exception handling in Workflow is somewhat different than how we do in normal .NET application. Below is the numbered snapshot of how we can handle exceptions in Workflow.

- 1 - We have small tab which says view exceptions. If you click on view exception you will be redirected to a workflow design only for exception as shown in numbered snapshot 2.
- 2 - This is the workflow which will execute in case we have exceptions. We have put a code activity which points to a method called as raiseException. In case of exception in the workflow this path will be followed.

![](img/2f7f6d57daf7bad0a388e880ce82d059_340_0.png)

Figure 17.6 : Workflow with exception handling

## (I) What is the use of XOML files?

Twist : How can we serialize workflows?

Windows Workflow Foundation gives developers a declarative way to create workflows by using XAML. See WPF chapter for more details about XAML. These markup files are stored with XOML (Extensible Object Markup Language) extension. In the below snapshot you can see Workflow1.xoml file created by designer. Markup file can also have code behind. The whole concept of having code behind for XOML file is to separate the presentation from logic.

In the below code snapshot we have made a simple XOML sample. Below is the explanation number wise :

- 1 - In order to create a XOML file you need to add sequential workflow with separation. Which means that XOML file will be created with a behind code.
- 2 - Currently we have two activity code3 and code1. Below is the XOML file contents

```
<?Mapping XmlNamespace="ComponentModel"
ClrNamespace="System.Workflow.ComponentModel"
Assembly="System.Workflow.ComponentModel" ?>
<?Mapping XmlNamespace="Compiler"
ClrNamespace="System.Workflow.ComponentModel.Compiler"
Assembly="System.Workflow.ComponentModel" ?>
<?Mapping XmlNamespace="Activities"
ClrNamespace="System.Workflow.Activities"
Assembly="System.Workflow.Activities" ?>
<?Mapping XmlNamespace="RuleConditions"
ClrNamespace="System.Workflow.Activities.Rules"
Assembly="System.Workflow.Activities" ?>
<SequentialWorkflow x:Class="WorkflowSeq.Workflow1"
x:CompileWith="Workflow1.xaml.cs" ID="Workflow1" xmlns:x="Definition"
xmlns="Activities">
    <Code ExecuteCode="Mycode3" ID="code3" />
    <Code ExecuteCode="Mycode1" ID="code1" />
</SequentialWorkflow>
```

See the above snippet of the XOML file. You can see how the behind code is linked using the CompileWith attribute. Code forms the element of the SequentialWorkflow tag. One of the best thing with Markup is we can change the sequence just by changing the XOML file we do not need to compile the whole application again.

![](img/2f7f6d57daf7bad0a388e880ce82d059_341_0.png)

```
private static void CreateXoml()
{
    Workflow1 objwk1 = new Workflow1();
    WorkflowMarkupSerializer objSerializer = new WorkflowMarkupSerializer();
    TextWriter objTextWriter = new StreamWriter(@"C:\MyWorkflow.xml");
    objSerializer.Serialize(objwk1, objTextWriter);
    objTextWriter.Close();
    TextReader objTextReader = new StreamReader(@"C:\MyWorkflow.xml");
    Workflow objwk2 = (Workflow)objSerializer.Deserialize(objTextReader);
    objTextReader.Close();
}
```

Figure 17.7 : XOML in action

In the above snapshot one of the things to now is λ, A, and 5 numbered sections. These sections are not linked with the sample. But just to make you aware you can create serialize any workflow and deserialize them again using the textwriter object.

## (A) How can we pass parameters to workflow?

When you call the startworkflow function you can pass as name / value pairs using the dictionary object as shown in the figure below:

```
WorkflowRuntime workflowRuntime = new WorkflowRuntime();
workflowRuntime.StartRuntime();

workflowRuntime.WorkflowCompleted += OnWorkflowCompleted;

Type type = typeof(SequentialWorkflowConditions.MyWorkflow);
workflowRuntime.StartWorkflow(type,);
```

Figure 17.8 : Passing value to workflow

Note : As an IT professional it's useful to know what the difference is between Hype and usefulness. For instance if there is a new technology coming in many programmers just want to implement it because they want to learn it. But any new technology becomes useful if it is useful to the user. And Ajax is one of the technologies which will be useful as it really makes the user experience really good. You can get the Atlas Ajax setup in CD.

## (B) What problem does Ajax solve?

In order to answer this question first let's understand how does browser and server work when we request any website. Below figure depicts pictorially the web environment. When client sends data to the server it post backs form element data, hidden fields, images, cookie information to the server and server make the page and sends the same information back to the browser. The bad part this happens with every request and response.

Below are the issues with the above model :

- Unnecessary data transfers : In the above model unnecessary data is transferred between client and server. For instance the whole page is posted and refreshed even when we want small data of the page to be refreshed.

![](img/2f7f6d57daf7bad0a388e880ce82d059_343_0.png)

Figure 18.1 : The problem

- Synchronous processing : When a user requests for a page he has to wait until the complete round trip happens. In short the request / response work on a synchronous model rather than asynchronous which makes user experience very difficult. How many times it has happened that you are requesting a page and you see the below screen...frustrating right.

![](img/2f7f6d57daf7bad0a388e880ce82d059_344_0.png)

- Unnecessary processing by server : Because we are posting unnecessary information to the server, the server is overloaded with unnecessary processing.

## (B) What is Ajax?

Ajax is a set of client side technologies that provides asynchronous communication between user interfaces and web server. So the advantages of using Ajax are asynchronous communication, minimal data transfer and server is not overloaded with unnecessary load.

## (B) What is the basic fundamental behind Ajax?

XMLHttpRequest is the basic fundamental behind Ajax. This allows the browser to communicate to a back end server asynchronously. XMLHttpRequest object allows the browser to communicate with server without making post backs.

## (B) What is JSON?

JSON is a very lightweight data format based on a subset of the JavaScript syntax, namely array and object literals. JSON allows communicating with server in a standard way. JSON is used as communication notation instead of XML.

```
var oBike = {
    "color" : "Green",
    "Speed" : 200,
};
alert(oBike.color); //outputs "Green"
alert(oBike.Speed); //outputs 200
```

The above code creates an object bike with two properties Color and Speed.

## (B) How do we use XMLHttpRequest object in JavaScript?

Below is a code snippet which shows how to use XMLHttpRequest object. In this code snippet we are sending a GET request on the local IIS. Below is the explanation of the code snippet according to the numbers specified in the code snippet.

- 1,2,3,4 - This is like checking which is this browser and create the objects accordingly. XMLHttpRequest objects have different ways of technical implementation according to different browsers. In Internet explorer it's an ActiveX object but in other browsers its XMLHttpRequest. So if window.XMLHttpRequest does not return null then we can create XMLHttpRequest object. If it returns null then we can try creating the ActiveX object Microsoft.XMLHTTP. In case it fails probably we have an older version of XML that is MSXML2. So in the error handling we will try to create the MSXML2 object.

- 5 - In this snippet we OPEN the connection to the local host server and specify what type of request we are using. In this case we are using the GET method.

- 6 - Finally we make a request to the server.

- 7 - Here we get the request sent by the server back to the client browser. This is a blocking call as we need to wait to get the request back from the server. This call is synchronous that means we need to wait for the response from the server.

```
<SCRIPT Language="javascript">
sendXMLHttpRequest();
function sendXMLHttpRequest()
{
var xmlHttpObj;
if (window.XMLHttpRequest)
{
xmlHttpObj = new XMLHttpRequest();
}
else
{
try(xmlHttpObj = new ActiveXObject("Microsoft.XMLHTTP"));
catch(e)
(xmlHttpObj = new ActiveXObject("Msxml2.XMLHTTP"));
}
xmlHttpObj.open("GET","http://localhost/",false);
xmlHttpObj.send();
alert(xmlHttpObj.responseText);
}
</script>
```

Figure 18.3 : Basic XMLHTTP code

## (B) How do we do asynchronous processing using Ajax?

```
xmlHttpObj.onreadystatechange = function1();
```

Above is the code snippet which will help us to do asynchronous processing. So function1() will be called when the XMLHTTP request object goes to on ready state change.
