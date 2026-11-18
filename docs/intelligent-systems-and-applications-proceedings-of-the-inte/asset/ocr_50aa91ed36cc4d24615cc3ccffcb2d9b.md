![](bbox=[0.283, 0.106, 0.715, 0.326])

# Fig. 2. XMPP Architecture

features and its architecture is shown in Fig. 2.

In an SOA architecture, the search processes are performed in UDDI, which could have a performance issue in searching for services while the number of services is large. The researches that are relevant to service registry load reduction can be classified into the following categories: algorithm-based, architecture-based, and tool-based.

In algorithm-based way to reduce the load, algorithms are used to dynamically allocate services [10], or binding services dynamic [3], or using the service process engine to spread the load [4].

In architecture based way to reduce the load, Banerjee proposed DUDE (Distributed UDDI Deployment Engine), that uses DHT (Distributed Hash Tables) collection of multiple UDDI registration status, which allows service requesters to search multiple UDDI [1]. Cao proposed MALD (Mobile Agent based LoaD balancing) framework, which uses mobile agent to implement distributed web server load balancing [5]. Mondjar proposed a p2pWeb model for dynamically load balancing and self-regulation [7].

In tool-based way to reduce the load, Nakai proposed a server-based load balancing policy for worldwide distributed web servers, and designed a new protocol to limit the redirection rates, and reduce response time [8]. Binder proposed a self-organizing SOA. The self-organizing SOA should have self-configuring, self-optimizing, self-regulation, self-protection and other functions. In addition, self-organizing SOA can simplify the maintenance of complex software systems [2].