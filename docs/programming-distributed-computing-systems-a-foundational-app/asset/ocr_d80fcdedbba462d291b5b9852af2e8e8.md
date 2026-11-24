Once again, we need to assign types to the different channels in the program, namely b, t, and f. So, the full executable program in Pict would read as follows:

```
run (new b:^[][^[]]
(b?[t f] = f![] { - represents false - }
|(new t:^[]
(new f:^[]
(b!t f]
|(t?[] = print!"True"
|(f?[] = print!"False"))))))
```

We can declare a new Boolean type using the type keyword. Furthermore, Pict allows for more than two declarations to precede a process: (Dec1 Dec2 Proc) is translated to (Dec1 (Dec2 Proc). Likewise, composition of processes can apply to more than two processes: (Proc1 | Proc2 | Proc3) is translated to (Proc1 | (Proc2 | Proc3)). So the preceding example could have been written as follows:

```
run (type Boolean = ^[][^[]]
new b:Boolean
(b?[t f] = f![] { - represents false - }
|(new t:^[]
(new f:^[]
(b!t f]
|(t?[] = print!"True"
|(f?[] = print!"False"))))))
```

The channel b that represents false in this program is an arbitrary choice (any other channel name could have been used). Process definitions in Pict allow to abstract over these channel names, and represent the same as process declarations in the π calculus. We can declare:

```
def tt[b:Boolean] = b?[t f] = t![]
and ff[b:Boolean] = b?[t f] = f![]
```

The parameters of a definition must be explicitly annotated with a type. Declarations are implemented as a creation of a new channel with replicated input on it. That way, process invocation is the same as writing over the process declaration channel. For example, the preceding definition is translated into:

```
new tt::[Boolean]
new ff::[Boolean]
(tt?*[b:Boolean] = b?[t f] = t![]
|ff?*[b:Boolean] = b?[t f] = f![]
```