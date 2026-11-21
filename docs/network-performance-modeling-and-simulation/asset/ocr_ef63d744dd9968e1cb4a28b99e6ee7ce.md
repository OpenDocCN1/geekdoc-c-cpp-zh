# CHAPTER 6
PROCEDURES FOR ESTIMATING AND GUARANTEEING DELAYS IN HIGH SPEED COMMUNICATION NETWORKS
Sridhar Seshadri and Vijay Srinivasan

# 6.1. INTRODUCTION

Emerging high speed broadband networks, such as those based on the Asynchronous Transfer Mode (ATM), will carry a variety of traffic such as video, voice and data. Customers using these networks will expect guarantees on several aspects of the service they receive. The service quality metrics include the average and maximum time to deliver packets, variability in delivery times from packet to packet, and packet loss. Guarantees to customers can be provided in one of two ways: (i) hard guarantees can be given on each of these quality measures, such as the maximum delay will not exceed 200 ms; (ii) soft guarantees can be made in a similar fashion, for example by specifying that the probability that the delay will exceed 200 ms will be less than 10^-5. In either case, such guarantees need to be decided and given in real-time every time a customer requests a new connection. Moreover, such service guarantees would have to be built into a pricing scheme that combines other factors (such as the actual usage by the customer and performance delivered by the service provider).

The problem of determining feasible sets of guarantees has attracted a lot of attention. The focus of this paper is on delay guarantees.