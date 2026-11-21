![](bbox=[0.15, 0.1, 0.82, 0.56])

FIGURE 10.8 Architecture of Mobile agent-based trustworthy infrastructure.

in a new way. By analyzing the calling pattern of the smartphone user, we may calculate the trust value of different persons. The trust value is dependent on frequency, intimacy, and recency. Based on that trust value, a local social network can be made where only the people directly connected through call are involved. Next, based on the different local social networks of different users, a global social network can be made. In the global social network, all the local social networks are connected. This aspect of MCC is given in detail by Kim and Park [16] and Chen et al. [17].

For implementation, we may extract the call details of a smartphone user. Then, we may create a local social network of each user by calculating the trust value based on the call behavior pattern. Also, the rank of each associated user is made based on the trust value. Next, we need to send each user’s data to the cloud server for the creation of a global social network. A global rank is made there to facilitate the creation of the global social network. This particular kind of application may be interesting and effective for social network providers as well as mobile users. Figure 10.9 shows the dependencies of call behavior trust.

Table 10.1 describes the different parameters used to determine the trust values of different users in the existing model.

Call frequency is related to the total number of calls between two smartphone users.