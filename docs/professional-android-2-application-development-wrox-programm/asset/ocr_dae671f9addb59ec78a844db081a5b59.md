Before you can access Internet resources, you need to add an INTERNET uses-permission node to your application manifest, as shown in the following XML snippet:

```
<uses-permission android:name="android.permission.INTERNET"/>
```

Listing 5-26 shows the basic pattern for opening an Internet data stream.

# LISTING 5-26: Opening a data stream

```
String myFeed = getString(R.string.my_feed);
try {
    URL url = new URL(myFeed);
    URLConnection connection = url.openConnection();
    HttpURLConnection httpConnection = (HttpURLConnection)connection;
    int responseCode = httpConnection.getResponseCode();
    if (responseCode == HttpURLConnection.HTTP_OK) {
        InputStream in = httpConnection.getInputStream();
        // ... Process the input stream as required ...
    }
} catch (MalformedURLException e) {
} catch (IOException e) {
}
```

Android includes several classes to help you handle network communications. They are available in the java.net.* and android.net.* packages.

Later in this chapter is a fully worked example that shows how to obtain and process an Internet feed to get a list of earthquakes felt in the last 24 hours.

Chapter 13 features more information on managing specific Internet connections, including information on monitoring connection status and configuring Wi-Fi access point connections.

# Using Internet Resources

Android offers several ways to leverage Internet resources.

At one extreme you can use a WebView to include a WebKit-based browser View within an Activity. At the other extreme you can use client-side APIs such as Google’s GData APIs to interact directly with server processes. Somewhere in between, you can process remote XML feeds to extract and process data using a Java-based XML parser such as SAX or the more efficient XmlPullParser.

Detailed instructions for parsing XML and interacting with specific web services are outside the scope of this book. That said, the Earthquake example, included later in this chapter, gives a fully worked example of parsing an XML feed using the SAX parser.

If you’re using Internet resources in your application, remember that your users’ data connections are dependent on the communications technology available to them. EDGE and GSM connections are notoriously low-bandwidth, while a Wi-Fi connection may be unreliable in a mobile setting.