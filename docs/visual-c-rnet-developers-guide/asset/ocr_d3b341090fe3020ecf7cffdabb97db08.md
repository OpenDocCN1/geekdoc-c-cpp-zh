A wire protocol isn’t enough to create a message flow. The wire protocol describes the data package, but doesn’t describe the method used to move the data from point A to point B. A SOAP message also relies on a transport protocol. The most popular transport protocol in use today is HTTP. SOAP messages can also rely on other transport protocols such as SMTP (for e-mail-type transfers) or HTTPS (if you require a secure connection). In fact, some developers are working on a Queued Component approach for SOAP that relies on SMTP to process the messages asynchronously.

Figure 11-1: shows a common SOAP message configuration. This is an actual SOAP message divided into its component parts for easy analysis. Notice the SOAP message formatting. This isn’t the only way to wrap a SOAP message in other protocols, but it’s the most common method in use today.

![](bbox=[0.203, 0.285, 0.62, 0.665])

Figure 11-1: SOAP messages appear as part of other protocols.

The next three sections are going to show you how a SOAP message actually appears during transmission. We’ll use Figure 11-1 as an aid for discussion. It’s the only time we’ll explore a complete request or response, since you only need to worry about the SOAP message in most cases. The first section will look at the HTTP portion of SOAP. The second will help you understand where XML comes into play. Finally, we’ll look at the SOAP message itself.

# Viewing the HTTP Portion of SOAP

The HTTP portion of a SOAP message looks much the same as any other HTTP header you may have seen in the past. In fact, if you don’t look carefully, you might pass it by without paying any attention. As with any HTTP transmission, there are two types of headers: one for requests and another for responses. Figure 11-1 shows examples of both types.