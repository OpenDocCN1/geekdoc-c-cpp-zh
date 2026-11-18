it needs a certain number of cores for this job. After computing the job, the slave tells the LM that the job has finished and that the resources used can be reclaimed.

# A Case Study for the MJ System.

First of all, before any normal users submit jobs, we assume that there are many jobs in the MJ system, so all computing resources are being used by the MJ system.

Now we assume that a normal user submits a 36-core job. In the pre-execute stage, the slave tells the LM that it has been assigned a 36-core job. The LM forwards this message to the MJS. After scheduling, the MJS tells the LM to swap 36 cores, which allows the normal user enough cores to execute the normal job. After the job is finished, during the post-execute stage, the slave tells the LM that the 36-core job has finished. Again, the LM forwards this message to the MJS and waits for the swap. Finally, all computing resources may be used by the MJ system again.

In this case study, we observe that the computing resources will be in use most of the time. We can therefore use all computing resources, solving the problem of resource fragments. This system is called the “malleable job scheduling system” since it can change the number of processors doing jobs during execution.

# 3.2 Property and Constraint

At the beginning of the previous section, we assumed that there are stages of pre-execute and post-execute. However, some normal systems might not have these two stages. Without information about the normal jobs from these two stages, the MJ system cannot work. It is still possible to allow these systems to work with the MJ system by using a program that polls for information about the normal jobs, and forwards this information to the LM, as we did in the two stages. Naturally, this polling introduces some delays to the overall flow of the systems.

However, not all normal systems can be combined with the MJ system. If the normal system can detect on its own that the computing resources are being used, it may think that these resources are busy, so it will not assign new jobs to that node. In other words, normal systems which are not capable of pre-empting MJ jobs cannot work with the MJ system.

# 3.3 Resource Allocation

In different situations, we have different goals to scheduling resources. We will now describe two scheduling methods.

+   1. Different Users

In order to assign resources fairly, the MJ system assigns resources to users according to each user’s specific weighting, which may depend on the price the user is willing to pay. For example, if a user pays double the price, he may be allowed double the amount of computing resources than other users.

As an example, let us assume that there are users A, B and C. The weight ratio of A, B, C is 1:1:2, the idle computing resources are 90 cores, A wants to use 20 cores, B