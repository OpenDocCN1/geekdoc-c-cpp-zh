Let's try to understand the duplex concept by doing a small sample. The code snippet is as shown in the above figure. We will extend the previous sample which was shown in the first question only that now we will provide the notification to the client once the doHugeTask is completed.

The first step is to change the service class. Above is the code snippet of the service class. Again we have numbered them so that we can understand how to implement it practically line by line. So below is the explanation number by number :

+   1. In the service contract attribute we need to specify the callbackcontract attribute. This CallBackContract attribute will have the interface which will define the callback.

+   2. This is the interface which client will call. In order that it should be asynchronous we have defined the one way attribute on the doHugeTask method.

+   3. This is the most important interface. As it forms the bridge of communication between server and client. The server will call the client using Completed method. Client needs to provide implementation for the completed method at the client side and server will call that method once it completes the doHugeTask method.

![](bbox=[0.09, 0.36, 0.94, 0.86])

# Figure : 15.20 Duplex Client side code