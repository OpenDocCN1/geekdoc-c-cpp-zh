# 31.3.7 List Operations

Containers provide list operations:

# List Operations

q=c.insert(p,x)
Add x before p; use copy or move

q=c.insert(p,n,x)
Add n copies of x before p; if c is an associative container, p is a hint of where to start searching

q=c.insert(p,first,last)
Add elements from [first:last) before p;
not for associative containers

q=c.insert(p,{elem})
Add elements from initializer_list {elem} before p; p is a hint of where to start searching for a place to put the new element;
for ordered associative containers only

q=c.emplace(p,args)
Add element constructed from args before p;
not for associative containers

q=c.erase(p)
Remove element at p from c

q=c.erase(first,last)