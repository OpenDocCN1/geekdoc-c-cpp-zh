![](bbox=[0.25, 0.08, 0.75, 0.36])

Fig. 4. The Event-Driven Push in the Notification Service

# 4.4 Filter

The goal of filter is make our system achieve the functional requirements of the event-driven server push. We designed a loop function to compare the data from data collector with the user information and criteria from the criteria repository. Only when data positively hits the comparison result from the filter, the push function can then push data to browsers. There are three major steps in our implementation of the Filter function. The first one is that the filter function will identify the consistency through compare the constructed data stored in criteria repository. It compares the name of data field in database with constructed data received from data collector in real-time. The second step is that it will identify whether the values of the operator in both in criteria repository and real-time data is consistent or not. In the last step, the filter function will compare the size of value between both of them. It will push results which are satisfied with the rules back to browsers. Only the information matching the criteria in all the tree steps can be push to the client browser. In contrast, it pushes uninterrupted real-time data to front-end directly.

# 5 Evaluation

We had done some experiments for the performance evaluation of our proposed notification service. We use the Apache HTTP Server benchmarking tool (ab) which is a tool integrated with the Apache web server for evaluating the HTTP server performance.