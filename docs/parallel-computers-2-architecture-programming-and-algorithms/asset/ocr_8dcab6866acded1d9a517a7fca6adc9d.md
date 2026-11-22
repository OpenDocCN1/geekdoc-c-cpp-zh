```
<power>::= : 2; s
<multiplier>::= : n; 16; 8G; 9.5
<factor>::= n * m; 64^2; n * 128 + 32^2
<comment>::= : ; (bipolar ECL)
```

# A.2 E UNITS

```
<E symbol>::= B|Ch|D|E|F|IO|P|U|S
<E identifier>::= < E symbol > ( < pipelined > ) ( < digit > )
<operation time in ns>::= < multiplier > ( < comment >
< bit width of operation>::= < multiplier >
( < bit width of operation > ), < multiplier > ( < comment >
< E unit>::= < E identifier > ( < operation time in ns > ) ( < bit width of operation > ) ( < comment >
```

# Examples

```
<E identifier>::= E; F12; Bp46
<operation time in ns>::= : t; (4 milliseconds)
< bit width of operation>::= b; (4 Bytes); 16, 32
< E unit>::= E; F12 32^2 (*); S(omega)
```

# A.3 M UNITS

```
<M symbol>::= M|O
<M identifier>::= < M symbol > ( < pipelined > ) ( < M identifier > < digit > )
<access time in ns>::= < multiplier > ( < comment >
<number of words>::= < multiplier > *
( < number of words > ) ( < comment > ) *
<bits in word accessed>::= < multiplier > ( < comment >
<size of memory>::= < number of words > / < bits in word accessed >
( < comment >
<M unit>::= < M identifier > ( < access time in ns > ) ( < size of memory > ) ( < comment >
```

# Examples

```
<M identifier>::= Mp; M1; M2; M3; OI6
<access time in ns>::= 100; (4 milliseconds)
<number of words>::= n*; (1, 2 or 4 MBytes)*;
<bits in word accessed>::= b; 32
<size of memory>::= n*b; n^2; n*: *; 32; 2K * 8 * 64
<M unit>::= M; O16 32^2; M 2k,4 (2716 EPROM); M 8,64.64
```