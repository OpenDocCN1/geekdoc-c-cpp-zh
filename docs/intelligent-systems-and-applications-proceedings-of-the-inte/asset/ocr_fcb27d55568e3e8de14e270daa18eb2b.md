service. Fig. 6 describes that it almost consume no memory for the common HTTP request no matter how many concurrent requests are received from the client sides. The test results show that the Server-Sent Event cost much more memory than common HTTP implementation. It almost reaches the upper bound of memory utilization when the concurrent request number is 500 or more. On the other hand, we can see that the number of criteria consume almost the same memory size as the Server-Sent Event. This can be much improved in the future.

![](bbox=[0.25, 0.21, 0.85, 0.43])

# Fig. 7. Stability of the Notification Service

Finally, we evaluate the reliability of our proposed notification service. Each test request in the experiment includes three properties, connection, length and exception. As shown in Fig. 7, the failure rates of concurrent requests are less than 5%. General speaking, the results is not acceptable for a requirement of a reliable service. But for the case of a dynamic web service, it was reasonable because of the reason of failure request were all belongs to length property in the experiment. It is because that content-type of html varies for each respond. This will result in the performance illustrated in Fig. 7, and it is reasonable.

# References

+   1. Polling, http://en.wikipedia.org/wiki/Polling_(computer_science)
+   2. Long polling, http://en.wikipedia.org/wiki/Push_technology
+   3. pubsubhubbub, https://code.google.com/p/pubsubhubbub/
+   4. WebSocket, http://en.wikipedia.org/wiki/WebSocket
+   5. Server-Sent Event, http://www.html5rocks.com/en/tutorials/eventsource/basics/
+   6. J. P. Martin-Flatin: Push vs. Pull in Web-based Network Management. In: Proceedings of the Sixth IFIP/IEEE International Symposium on Integrated Network Management, pp. 3-18, (1999)