+   - An information node is not always running.
+   - The structure in which information is stored is not always the most convenient structure for a consuming information process.
+   - If the structure of an information collection is changed, it may affect all information processes that use it.

# Solution

Open a communication link with the remote information node and exchange the information and associated commands using an agreed-upon protocol.

The full exchange is described below and it is illustrated in Figure 6.2 that follows:

+   1. The information process makes a request to the remote information service, passing parameters that described the request.
+   2. The remote information service formats the request and its parameters into an INFORMATION PAYLOAD and sends it to the information node where the information collection resides.
+   3. The information payload is received, unpacked, and the parameters are used to invoke a local information service.
+   4. The results of the local information service are formatted into another information payload and sent back to the originator to be returned to the information process.

![](bbox=[0.14, 0.59, 0.76, 0.84])

Figure 6.2 Information Request solution.