returns null then we can try creating the activex object Microsoft.XMLHttp.object. In case it fails probably then probably we have an older version of XML that is MSXML2. So in the error handling we will try to create the MSXML2 object.

+   5 - In this snippet we OPEN the connection to the local host server and specify what type of request we are using. In this case we are using the GET method.

+   6 - Finally we make a request to the server.

+   7 - Here we get the request sent by the server back to the client browser. This is a blocking call as we need to wait to get the request back from the server. This call is synchronous that means we need to wait for the response from the server.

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

# (B) How do we do asynchronous processing using Ajax?

```
xmlHttpObj.onreadystatechange = function1();
```

Above is the code snippet which will help us to do asynchronous processing. So function1() will be called when the XMLHTTP request object goes to on ready state change.