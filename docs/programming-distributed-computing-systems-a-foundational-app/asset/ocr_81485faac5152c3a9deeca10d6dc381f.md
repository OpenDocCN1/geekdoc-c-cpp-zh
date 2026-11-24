In particular, the only capability needed by entrap m is the input capability,
in m.

With the objective primitive for opening ambients, it is possible to create a
restricted version of subjective ambient dissolution, to be used with an opening
capability, as follows:

```
acid n.P \triangleq acid[out n.open n.P]
n[acid n.P | Q] | open acid \rightarrow* P | Q.
```

However, in this case, it is necessary to have two capabilities associated with
ambient n, the exit capability out n and the opening capability open n. Furthermore,
it must be possible to locate the helper process, open acid, at the same level
as ambient n.

Similarly, with the subjective primitives for moving ambients, it is possible to
create restricted versions of objective ambient movement:

```
allow n \triangleq !open n
mv in n.P \triangleq (vk)k[in n.enter[out k.open k.P]]
mv out n.P \triangleq (vk)k[out n.exit[out k.open k.P]]
n![P] \triangleq n[P | allow enter]
n'![P] \triangleq n[P | allow exit]
n!![P] \triangleq n[P | allow exit] | allow exit.
```

These definitions assume that k, enter and exit are fresh variables, i.e.,
(k, enter, exit) \notin fv(P). They are to be used as follows:

```
mv in n.P | n!![Q] \rightarrow* n!![P | Q]
n!![mv out n.P | Q] \rightarrow* P | n!![Q].
```

For example, consider the following reduction, assuming that k is fresh, that
is, k \notin fv(P) \cup fv(Q), where we sometimes underline the subexpression that we are
currently considering for pedagogical purposes:

```
mv in n.P | n![Q]
\triangleq (vk)k[in n.enter[out k.open k.P]] | n[Q | !open enter]
\equiv (vk)(k[in n.enter[out k.open k.P]] | n[Q | !open enter]))
\rightarrow (vk)n[k[enter[out k.open k.P]] | Q | !open enter]
\rightarrow\rightarrow (vk)n[k[] | enter[open k.P] | Q | !open enter]
\equiv (vk)n[k[] | enter[open k.P] | Q | open enter | !open enter]
```