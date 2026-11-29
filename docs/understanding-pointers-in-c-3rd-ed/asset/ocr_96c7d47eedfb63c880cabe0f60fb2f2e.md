# Case (d):

Lastly, when the nodes being compared are not adjacent and p is not pointing to the first node, the following operations are performed:

```
temp = q -> link ;
q -> link = p -> link ;
p -> link = temp ;

r -> link = q ;
s -> link = p ;

temp = p ;
p = q ;
q = temp ;

s = q ;
q = q -> link ;
```

You can trace these operations with the help of Figure 5.8.

![](bbox=[0.51, 0.14, 0.98, 0.84])

Figure 5.8

If p -> data is not greater than q -> data then the only changes required are:

```
s = q ;
```