# Allocator Propagation

+   in certain contexts, must consider if and how allocators should be propagated between container objects

+   lateral propagation refers to propagation of allocator when copying, moving, and swapping containers:

+   when container copy/move constructed, what allocator does new container receive?

+   when container copy/move assigned, what allocator does copied-to/moved-to container receive?

+   when containers swapped, what allocator does each container receive?

+   deep propagation refers to propagation of allocator from parent container to its descendants in hierarchy of nested containers:

+   if container contains types which themselves require allocators, how can contained elements be made aware of container's allocator so that compatible allocator can be used?

+   each allocator has its own lateral propagation properties, which can be accessed via `std::allocator_traits`

+   deep allocator propagation can be controlled via `std::scoped_allocator_adaptor`