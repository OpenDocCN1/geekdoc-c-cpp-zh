```
mersenne_twister_engine<UI,w,n,m,r,a,u,d,s,t,c,l,f>
```

# §iso.26.5.3.2

```
subtract_with_carry_engine<UI,w,s,r>
```

```
x
=
i+1
( axi ) mod b
where b = mr - ms + 1
and a = b - ( b - 1 ) / m
```

The UI parameter for a standard random number engine must be an unsigned integer type. For linear_congruential_engine<UI,a,c,m> ,

if the modulus m is 0, the value numeric_lim-

its<result_type>::max()+1 is used. For example, this writes out the index
of the first repetition of a number:

```
map<int,int> m;
```