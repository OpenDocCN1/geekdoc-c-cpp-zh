+   - An HttpWebRequest is created with several properties set. The key is the Method and the ContentType. The Method is set to POST and the ContentType is set as a JSON data packet.

+   - Finally, BeginGetResponse() is called. This results in the web request being made asynchronously.

+   - When the response returns, a call is made into the method ProcessHttpResponseAndForget(). This method handles the callback event.

+   - The ProcessHttpResponseAndForget() method, shown in the following code block, does nothing more than close the web request when it is finished.

```
```csharp
private void ProcessHttpResponseAndForget(IAsyncResult iar)
{
    HttpWebRequest request = (HttpWebRequest)iar.AsyncState;
    HttpWebResponse response;
    response = (HttpWebResponse)request.EndGetResponse(iar);
    Console.Error.WriteLine("get response.");
    System.IO.StreamReader strm = new System.IO.StreamReader(
    response.GetResponseStream());
    string responseString = strm.ReadToEnd();
    response.Close();
}
```
```

Figure 5-7 shows that a record has been successfully entered into TwtMstr for the supplied user id.

![](bbox=[0.15, 0.5, 0.93, 0.86])