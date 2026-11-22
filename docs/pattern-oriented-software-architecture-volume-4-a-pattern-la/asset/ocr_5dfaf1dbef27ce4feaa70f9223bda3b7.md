# Leasing **

When realizing an Object Manager (492), Resource Pool (503), Resource Cache (505), Lazy Acquisition (507), LEASING (517), AUTOMATED GARBAGE COLLECTION (519), or Counting Handle (522) structure in which resource allocation crosses distribution boundaries ...

... we need to ensure that resource-constrained applications always release resources in a timely manner.

❖❖❖

Applications working with a constrained set of resources need to ensure that resources are returned after use. Unless resource clients explicitly terminate their relationship with resource providers and releases the resources, they may retain unused resources needlessly. However, a crashed client is unable to release resources, and a rogue client may be unwilling to do so.

In a typical scenario, a client asks a provider for one or more resources. Assuming the provider grants the resources, the client can then start using them. Either the client or the provider may crash, or the provider may no longer offer some of its resources, or a client may have a defect that prevents correct return of a resource. However, unless resource providers are explicitly informed that resources are no longer used, the resource will leak, which could lead to resource exhaustion. And unless clients are explicitly informed that the resources are no longer available, they may continue to hold invalid resources.

Therefore:

Have the provider create a lease for each resource held by clients. Include a time duration in the lease that specifies how long a client can use the resource. After the time duration expires, release the reference to the resource in the client and the resource in the provider.

![](bbox=[0.16, 0.76, 0.88, 0.9])