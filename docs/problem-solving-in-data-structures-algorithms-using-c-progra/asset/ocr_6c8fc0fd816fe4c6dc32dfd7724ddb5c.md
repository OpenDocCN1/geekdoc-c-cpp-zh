+   1. Round Robbin: Round robin is the way of distributing requests in a sequential fashion. The request is sent to the server 1 then the next request is sent to server 2 and so on until we reach the end of the server list. Then when we reach the end, it is sent again to server 1. Round robin has a problem that a server, which is already busy, may get another request. Round robin also has a problem with sticky sessions. We want that a request to be sent to the same server the next time.
+   2. Another approach is to select server corresponds to the hash value of the data. Find the hash value of the data, mod the hash value by the number of servers. Assign the job to machine whose value we got after mod. Stick session problem is already solved in hash value approach. However, the problem of uneven load distribution is there, there is possible to have a more load sent to a server, which is already busy.
+   3. May be the load balancer know, how much load each server has or how busy each the server is. Moreover, will send the next request to the least busy server.
+   4. The server can be a specialized one serving image some serving video and some serving other data.

![](bbox=[0.25, 0.51, 0.72, 0.75])

# Problems of Load Balancing

Consider a customer who had selected some items in his buy cart on Amazon. When he selects another item then it should be added to the same cart so it should be sent to the same server. In addition, the user profile that is saved to one server and if the user request reaches the other server his profile