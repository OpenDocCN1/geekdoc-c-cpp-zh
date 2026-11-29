Exchange the values of x and t;
t2 is x's previous value
t2=x.exchange e(t,order)

Exchange the values of x and t;
memory order is order; t2 is x's previous value

b=x.compare_exchange e_weak(rt,t)
If b=(x.val==r t), x.val=t, otherwise rt=x.val; rt is a T&
b=x.compare_exchange e_weak(rt,t,o1,o2) b=x.compare_exchange e_weak(rt,t);
use o1 as the memory order when b==true;
use o2 as the memory order when b==false

b=x.compare_exchange e_weak(rt,t,order) b=x.compare_exchange e_weak(rt,t);
use order as the memory order (see §iso.29.6.1[21])

b=x.compare_exchange e_strong(r t,t,o1,o2)
Like b=x.compare_exchange e_weak(rt,t,o1,o2)

b=x.compare_exchange e_strong(r t,t,order)
Like b=x.compare_exchange e_weak(rt,t,order)

b=x.compare_exchange e_strong(r t,t)
Like b=x.compare_exchange e_weak(rt,t)