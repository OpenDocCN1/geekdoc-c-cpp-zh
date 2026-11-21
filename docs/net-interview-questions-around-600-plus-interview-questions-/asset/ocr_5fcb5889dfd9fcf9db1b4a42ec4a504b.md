Note : You can find the code for the same in 'WCF\OneWay folder. For generating the proxies you have to follow the same steps which are shown in the previous steps.

So run the server program first i.e. ServicesOneWay and run the client later. You will see the client runs the doHugeTask and moves ahead. So the client completion time is less than the server. One more thing to understand is that one way does not give any notification back of completion. So it's like fire and forget.

# (A) Can you explain duplex contracts in WCF?

In duplex contracts when client initiates an operation the server service provides a reference call back URI back to the client. So the client initiates a call using the proxy class and when server finishes its work it notifies the client using the callback channel. This is called as duplex messaging in WCF. If you remember in the previous question we had no way to know when the server finished its task.

![](bbox=[0.05, 0.35, 0.9, 0.89])

Figure 15.19 : Duplex Service code