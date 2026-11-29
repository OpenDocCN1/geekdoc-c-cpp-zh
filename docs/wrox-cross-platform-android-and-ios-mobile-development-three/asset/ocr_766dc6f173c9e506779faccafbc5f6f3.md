# Posting Data with POST

Now that you have learned how to get data from a service, you need to take a closer look at how to post data to a service. In this example, you look at posting data to a service with JSON.

First some background on the service: TwtMstr is a service that provides a number of enhancements to businesses that are using Twitter as part of their social media efforts. TwtMstr exposes a set of REST-based JSON web services that allow third-party applications to integrate with it. One of the features that TwtMstr provides is the ability to schedule Tweets to go out on Twitter in the future.

Listing 5-10 shows some example code that would schedule a post to be done in the future. The code will schedule a post one hour in the future.

![](bbox=[0.03, 0.315, 0.08, 0.375])

# LISTING 5-10: Posting data asynchronously

```
void HandleTweetTouchUpInside (object sender, EventArgs e)
{
    string Url = "http://www.twtmstr.com/WebServices/RemoteAPI.svc/ScheduleMessage";
    string DateToPost = DateTime.Now.AddHours(1).ToString("MM/dd/yyyy");
    string TimeToPost = DateTime.Now.AddHours(1).ToString("HH:mm");
    string Body = "({\"Id\":({\"UserName\":\"\\xxxx\",\"PassWord\":\"yyyyy\",\"AppKey\":\"blah\"}, +
    \"TwitterId\":\"zzzzz\",
    \"ReplyStatusId\":\"\", \"DateToPost\":\"\" + DateToPost + \"\",
    \"TimeToPost\":\"\" + TimeToPost + \"\", \"Tweet\":\"\" + TweetText.Text + \"\" });
    byte[] bodyData = UTF8Encoding.UTF8.GetBytes(Body);
    // Create the web request
    HttpWebRequest request = WebRequest.Create(Url) as HttpWebRequest;
    request.ContentLength = Body.Length;
    // Set type to POST
    request.Method = "POST";
    request.ContentType = "text/json";
    // Write the parameters
    StreamWriter stOut = new StreamWriter(request.GetRequestStream(),
        System.Text.Encoding.ASCII);
    stOut.Write(Body);
    stOut.Close();
    request.BeginGetResponse(new AsyncCallback(ProcessHttpResponseAndForget), request);
}
```

Found in the RemoteData/Main.cs of the download

Note the following in the code:

+   - You create the URL for calling this method. This is stored in the Url variable.
+   - The code creates a date and a time to post. In this simple example, the date and time are separate controls and are passed separately to the method.
+   - The body of the method is created. Ideally, this would be done with a custom object that is serialized. The reason for showing it here is merely to display the content. The body is put into a byte array.