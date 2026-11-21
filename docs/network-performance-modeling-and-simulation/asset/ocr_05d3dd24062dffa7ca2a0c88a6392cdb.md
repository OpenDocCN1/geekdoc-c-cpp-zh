algorithm. On the other hand, if a routing algorithm can only use a subset of the possible paths, then it is a partially adaptive algorithm. We will describe some fully adaptive routing algorithms in this section, and partially adaptive routing algorithms in the next section.

# 1.4.2.1. Virtual Network Algorithm

Deadlock-free adaptive routing can be achieved by partitioning a physical network into several virtual networks^15. A virtual network is a collection of sets of virtual channels in which there is no cyclic channel dependency. When a packet is generated, we can decide which virtual network will be used based on its source and destination, and this virtual network can provide all possible paths of adaptive routing for this packet without deadlock.

We can define a virtual network as follows:

Definition 5 Each virtual network is identified by a vector VN, where VN = {d1, d2, ..., dn-1}, and di = {0 or 1} for i ∈ [1, n-1]. A virtual network vnVN is defined as
vnVN = {
 the channels in dimension di, that point exclusively in
 the positive direction if di = 1
 the channels in dimension di, that point exclusively in
 the negative direction if di = 0
}

Fig. 1.14 shows an example of virtual networks for a 2-D torus. In shortest-path routing, a packet never changes the direction, e.g., from positive to negative, in any dimension on its path. Therefore, a packet stays in the same virtual network once it is injected. If there is no wrap-around connection, then these virtual networks are sufficient to provide deadlock-free adaptive routing. For an n-cube, there are at most n wrap-around connections which a packet may take. Thus we expand each virtual network into n + 1 levels. A packet starts at level 0, and moves to a higher level whenever it takes a wrap-around link. Fig. 1.15 shows the three level construction of the negative virtual network in a 2-D torus. We label a virtual channel as CVN,L(d0,...,dn-1),dir,dir, where VN = {d1,d2,...,dn-1} is the virtual network identification, L is the level for wrap-around connections, (a0,a1,...,an-1) is the coordinate of the source node of this link, dim is the current dimension (from 0 to n - 1), and dir is the virtual channel direction (dir = ddim if dim > 0).