p2=c.insert(p,x)
x is a value_type or something that can be copied
into a value_type (e.g., a two-element tuple);
p is a hint of where to start looking for an element
with x's key;
p2 points to the (possibly new) element with x's key

c.insert(b,e)
c.insert t(*p) for every p in [b:e)
c.insert({args})
Insert each element of the initializer_list args;
an element is of type pair<key_type,mapped_type>

p=c.emplace(args) p points to an object of c's value_type constructed
from args and inserted into c

p=c.emplace_hint(h,args) p points to an object of c's value_type
constructed from args and inserted into c;

h is an iterator into c, possibly used as a hint of
where to start to search for a place for the new entry

r=c.key_comp() r is a copy of the key comparison object;

ptg10564057

ordered containers only

r=c.value_comp() r is a copy of the value comparison object;