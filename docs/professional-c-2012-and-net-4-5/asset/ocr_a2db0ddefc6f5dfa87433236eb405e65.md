Unlike the request/response model that is used by browsers and web servers, websockets maintain an open connection. Whereas TCP sends a stream of bytes, websockets sends messages back and forth between the server and clients.

Not all browsers and web servers support the WebSocket protocol. Currently, Firefox 11.0 (MozWebSocket), Google Chrome 16, and Internet Explorer 10 provide such browser support. For servers, IIS 8 with ASP.NET 4.5 offers low-level WebSocket support.

# Chat Example

The WebSocket endpoint can be created using any type of handler or module. The following example uses an .ashx handler as the endpoint. The example is a simple chat program using the browser and web server. Each client or user connects to the web server, supplies their name to “register” with the chat server, and can then send simple text messages to the other users registered with the server.

First, here's the code for the browser. This is a very simple HTML page using jQuery to set up the WebSocket. jQuery provides an easy way to handle the WebSocket events on the page.

```
<!doctype html>
<html>
<head>
<meta http-equiv="X-UA-Compatible" content="IE=edge" />
<script src="Script/jquery-1.7.2.min.js" type="text/javascript"></script>
<title>WroxChat</title>
<script type="text/javascript">
$(document).ready(function() {
    var name = prompt("what is your name?");
    var url = "ws://localhost:8081/ws.ashx?name=" + name;
    ws = new WebSocket(url);
    ws.onopen = function() {
        $("#Messages").prepend("<b>Connected <br/></>");
        $("#sendMessage").click(function() {
            var val = $("#txtMessage").val();
            $("#txtMessage").val("");
            ws.send(val);
        });
    });
    ws.onmessage = function(e) {
        $("#ChatMessages").prepend(e.data + "<br/>");
    };
    $("#cmdLeave").click(function() {
        ws.close();
    });
    ws.onclose = function() {
        $("#ChatMessages").prepend("Closed <br/>");
    };
    ws.onerror = function(e) {
        $("#ChatMessages").prepend("Oops something went wrong <br/>");
    };
});
</script>
</head>
<body>
<input id="txtMessage" />
<input id="cmdSend" type="button" value="Send" />
<input id="cmdLeave" type="button" value="Leave" />
<div id="ChatMessages" />
</body>
</html>
```

This example is hosted on localhost. The url variable can be changed to any valid URL that would be hosting the example.