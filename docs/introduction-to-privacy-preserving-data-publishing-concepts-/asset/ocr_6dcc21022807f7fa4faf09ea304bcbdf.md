# DEFINITION 14.10 Trajectory anonymity for minimal distortion

Given a data set of trajectory paths D, an uncertainty threshold $\delta$, and an anonymity threshold $k$, the problem of trajectory anonymity for minimal distortion is to transform D into a $(k, \delta)$-anonymous data set $D'$, such that for trajectory $\tau \in D'$, there exists a $(k, \delta)$-anonymous group $G \subseteq D'$, $\tau \in G$, and the distortion between D and $D'$ is minimized [1].

# 14.3.2 The Never Walk Alone Anonymization Algorithm

The Never Walk Alone (NWA) anonymization algorithm in [1] can be summarized in three phases. The first phase, preprocessing, is to trim the starting and ending portions of the trajectories to ensure that they share the same time span. The second phase, clustering, is to group nearby trajectories together into clusters. The third phase, space translation, is to “push” some locations of a trajectory that fall outside cylindrical volume into the cluster. Each phase is described in details below.

# 14.3.2.1 Preprocessing

In real-world moving object databases, trajectories are very unlikely to have the same starting and ending points. Consider a city transport system. Many passengers travel from their home in uptown area to their workplaces in down-town area in the morning and go back home in the evening. Though they share a similar path and direction during the same period of time, their homes and workplaces are different. Enforcing $(k, \delta)$-anonymity on these scattered trajectories will result in poor data quality. Thus, the first step of NWA is to partition the input trajectories into groups of trajectories that have the same starting time and the same ending time.

The preprocessing is controlled by an integer parameter $\pi$: only one time-stamp every $\pi$ can be the starting or ending point of a trajectory [1]. For example, if the original data was sampled at a frequency of one minute, and $\pi = 60$, all trajectories are preprocessed in such a way that their starting and ending timestamps are mapped to full hours. We can first determine the starting timestamp $t_s$ and the ending timestamp $t_e$ of each trajectory, and then all the points of trajectory that do not fall between $t_s$ and $t_e$ are discarded. After this preprocessing step, trajectories are partitioned into equivalence classes with respect to their new starting and ending timestamps.

# 14.3.2.2 Clustering

Next, NWA clusters the trajectories into groups. First, NWA selects a sequence of pivot trajectories as cluster centers. The first pivot trajectory chosen is the farthest one from the center of the entire data set D. Then, the next pivot trajectory chosen is the farthest trajectory from the previous pivot. After a pivot trajectory is determined, a cluster is formed by taking the $(k-1)$-nearest neighbor trajectories as its elements. Then, assign remaining trajec-