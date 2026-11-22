![](bbox=[0.26, 0.08, 0.73, 0.34])

Figure 7.1 First Example Network for Braess's Paradox

strate these negative results by means of counterexamples, each of which uses a relatively simple network of four nodes. The first counterexample is one in which an increase in the waiting cost at one facility results in a decrease in the average total cost along all the routes used by customers in the individually optimal flow allocation. It is an example of what has become known in the literature as Braess's Paradox, named after the traffic engineer who first discovered and exhibited it in the context of vehicular traffic flow. In Braess's example (and ours, which is slightly different) the result is particularly dramatic, in that the cost at the facility in question is changed from zero to infinity. 1

# 7.4.1 Braess's Paradox

Consider the four-node network in Figure 7.1. All traffic enters the network (at rate \(\lambda\)) at node 1 and leaves the network at node 4. There are two routes. Route 1 consists of links (facilities) 1 and 2 and route 2 consists of links (facilities) 3 and 4. The cost functions on the links (facilities) are as follows:

```
G_1(\nu) = G_4(\nu) = \nu, \nu \ge 0,
G_2(\nu) = G_3(\nu) = 1, \nu \ge 0.
```

An individually optimal flow allocation allocates flows \(\lambda_1\) and \(\lambda_2\) to routes 1 and 2, respectively, so that the total flow is allocated,

```
\lambda_1 + \lambda_2 = \lambda,
```

\dagger Actually, Braess's Paradox is usually stated in the following equivalent form: adding a zero-cost link to an existing network can result in an increase in the total cost incurred by each user. Adding such a link, of course, is equivalent to having the link there all the time, but changing its cost from infinity to zero.