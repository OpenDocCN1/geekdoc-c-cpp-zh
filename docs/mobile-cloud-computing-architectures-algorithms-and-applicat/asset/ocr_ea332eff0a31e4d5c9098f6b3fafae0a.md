When both the home cloud domain and the adjacent cloud domain cannot handle the requests, they reject the request and the task is forced to run on the client device. The dropping probability for a new service request is denoted by

\( P_{new0} = \frac{\sum_{s \in \{S_{new} | A_{new}=0\}} \tau_{(S_{new}, A_{new})}}{\sum_{r=-2, r \neq -1} \left( \sum_{s \in \{S_{new} | A_{new}=r\}} \tau_{(S_{new}, A_{new})} \right)} \) (6.3)

The dropping probability for an interdomain service transfer request is denoted by

\( P_{int0} = \frac{\sum_{s \in \{S_{int} | A_{int}=0\}} \tau_{(S_{int}, A_{int})}}{\sum_{r=-2, r \neq -1} \left( \sum_{s \in \{S_{int} | A_{int}=r\}} \tau_{(S_{int}, A_{int})} \right)} \) (6.4)

where \( r \in \{1, 2, ..., N\} \) but \( r \neq n \) and \( \tau_{(S_{new}, A_{new})} \), \( \tau_{(S_{int}, A_{int})} \) are the probabilities of state according to a new service request and an interdomain service request.

# 6.3.1.5 Comparison of SMDP with Greedy Approach

A comparison between SMDP and the greedy scheme is presented in Figures 6.2 and 6.3. The greedy algorithm always looks for the next best choice. It never backtracks to a past choice and never looks ahead if the choice has a negative impact. In the greedy approach, the cloud system allocates as many VMs to any service request. Whereas in SMDP, VMs are allocated after checking the expected system gains and expanses. So, when the number

![](bbox=[0.15, 0.57, 0.85, 0.85])

FIGURE 6.2 Comparison of SMDP and greedy approach on dropping probability for interdomain transfer request.