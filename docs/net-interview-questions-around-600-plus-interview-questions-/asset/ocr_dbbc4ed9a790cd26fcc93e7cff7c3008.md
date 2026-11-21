Below figure depicts WCF fundamentals pictorially.

![](bbox=[0.22, 0.1, 0.77, 0.43])

# (I) what are the important principles of SOA (Service oriented Architecture)?

WCF is based on SOA. All big companies are playing big bets on SOA. So how can Microsoft remain behind? So in order to implement SOA architecture easily you need to use WCF.

SOA is based on four important concepts :

+   Boundaries are well defined

In SOA everything is formalized. The client who is consuming the service does not need to know how the implementation of the service is done. If you look at some old methodologies of communication like DCOM. Any changes at server level the client also has to change. So the server and client implementation was so much bound that changes need to be done at all places. In SOA the rule is if you do enhancement you do not need to change anything at the client. SOA based application only understands that there is an end point, contract and bindings.

> Note : Just to clarify shortly about end point and contract. Any SOA service is exposed through an end point. End point defines three important aspects What, Where and How. We will understand more details of the same in the later questions.

+   Services evolve

Change is the law of nature and services will also evolve. In SOA services can be versioned and you can host those services in new end points. For instance you have a service called as "SearchTickets (TicketNumber)" which gives details based on TicketNumber and its exposed on end point "ep1". Tomorrow you want make your SearchTickets service more useful by also providing an extra option of allowing him to search by passenger name. So you just declare a new end point "ep2" with service