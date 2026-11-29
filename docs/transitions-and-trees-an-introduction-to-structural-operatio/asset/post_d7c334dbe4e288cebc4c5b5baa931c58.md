
## 8.6 Channels as data – the $\pi$-calculus

In this section we give a short introduction to the $\pi$-calculus. This is a very different language for concurrency, where channel names are first-class values.

### 8.6.1 A process calculus of references

What if we send not just simple values but also names of channels in a communication? The $\pi$-calculus was devised by Robin Milner, Joachim Parrow and David Walker (Milner et al., 1992a,b) as a process calculus which will allow precisely that. The resulting calculus allows one to express and reason about the behaviour of concurrent systems whose communication pattern may change dynamically, i.e. processes whose interconnections can change as they interact. Here is a very simple example.

Alice has access to a resource $R$, which could be, say, a physical device or a program library. She can make use of $R$ by communicating with it on the channel $r$. Suppose Alice would like to enable Bob to use the resource as well. She has a channel $b$ which she uses for communication with Bob. Alice outputs the name $r$ on this channel, and Bob can then use the channel to send a request (whose name is $d$) to $R$. Expressed as a transition, this would look as follows in the $\pi$-calculus:

```
$\overline{b}.A_1 \mid b(x).\overline{x}d.B_1 \mid R \xrightarrow{\tau} A_1 \mid \overline{x}d.B_1 \mid R.$
```

Here, $r$ is used in two different ways. First, $r$ is seen as the name of a data object which is transferred between Alice and Bob. Next, $r$ is seen as the name of the communication channel used in communication with $R$.

This notion of reference passing has many counterparts in the setting of communication – and not only when computers are involved. For instance, the topic of a phone conversation may be a phone number.

In fact, the notion of transfer of references is very general and versions of the \(\pi\)-calculus have been successfully used to describe phenomena as diverse as object-oriented programs (Sangiorgi, 1998; Walker, 1991), cryptographic protocols (Abadi and Gordon, 1999), biochemical processes (Regev et al., 2001) and workflow processes in human organizations (Puhlmann and Weske, 2005).

### 8.6.2 Syntax

The \(\pi\)-calculus has two syntactic categories:

- the syntactic category of *processes* **Proc**, where \(P \in \mathbf{Proc}\) (sometimes we also use \(Q\) as a metavariable for processes)
- the syntactic category of *names*, where \(n, x, c \in \mathbf{Names}\); we assume that **Names** is a countably infinite set\(^5\)

The formation rules are

```
P ::= (\(\nu n\))P_1 | P_1 | P_2 | \overline{x}y.P_1 | x(y).P_1
| if x_1 = x_2 then P_1 | if x_1 \neq x_2 then P_1 | !P_1 | 0
```

The intuitive interpretations of these constructs are as follows. The *restriction* construct (\(\nu n\)) declares a new name \(n\) whose scope is \(P_1\). \(P_1 \mid P_2\) is the *parallel composition* of processes \(P_1\) and \(P_2\). The process \(\overline{x}y.P_1\) outputs a name \(y\) on the channel named \(x\) and continues as \(P_1\), whereas the process \(x(y).P_1\) inputs a name on the channel \(x\) and uses it to instantiate \(y\) in the \(P_1\) that follows. We have two tests for equality of names. In \(\text{if } x_1 = x_2 \text{ then } P_1\), if \(x_1\) and \(x_2\) are the same name, \(P_1\) is executed, otherwise the process terminates. In \(\text{if } x_1 \neq x_2 \text{ then } P_1\), \(P_1\) is executed only if \(x_1\) and \(x_2\) are distinct names. Finally, the *replication* construct \(!P_1\) denotes a process that can always start a new copy of the process \(P_1\). The \(\mathbf{0}\) process cannot do anything.

Note that in the \(\pi\)-calculus there is no variable assignments, no loops and no sequential composition. A process is able only to pass around names. Names, on the other hand, are now a very general notion; names can stand for either channels or variables. It turns out that this seemingly restrictive setting of name passing is in fact a very powerful one. To see this, remember that we need not physically transfer a resource (such as \(R\) in Section 8.6.1) to make others able to use it – transferring the ‘key’ to the resource suffices.

\(^5\) A set \(M\) is *countably infinite* if it is infinite and there exists a bijection \(f : M \to \mathbb{N}\) between \(M\) and the natural numbers.

This observation has been made precise and helped establish one of the first major results about the \(\pi\)-calculus, namely that one can use it to implement the \(\lambda\)-calculus by means of an encoding (Milner, 1992).

### 8.6.3 A tiny example

Here is a tiny \(\pi\)-calculus process \(P\) that contains three parallel components:

```
\((\nu a)(\overline{a}.0 \mid a(w).\overline{w}.0) \mid (\nu d)x(z).\overline{z}d.0.\) (8.1)
```

Notice how the restriction construct describes the scope of the names.

- All three components know the names \(x\) and \(e\); these names are not under the scope of any restriction and are said to be *free* in \(P\).
- The components \(P_1\) and \(P_2\) know the name \(a\), and \(a\) is said to be *bound* in \(P_1 \mid P_2\).
- The component \(P_3\) knows \(d\); \(d\) is bound in \(P_3\).

The process \(P\) can perform a communication over the channel \(x\); after this communication, \(P_1\) is the empty process and should disappear. On the other hand, \(P_3\) now knows the name \(a\) and, since \(z\) becomes instantiated to \(a\), \(P_3\) can send \(d\) on the channel \(a\). In other words, the *scope* of \(x\) is extended as *the result of a communication*. The semantics of the \(\pi\)-calculus must be able to express this phenomenon, which is known as *scope extrusion*.

### 8.6.4 Free and bound names

We see that there are two binding constructs in the \(\pi\)-calculus, namely the input prefix \(x(y).P\) and the restriction construct \((\nu x)P\). Both of these bind the name \(x\) within the continuation \(P\).

Given this observation, we can then make the notions of free and bound names precise.

### Definition 8.10 The set of free names of a process \(P\) is defined inductively

```
fn((νx)P₁) = fn(P₁) \ {x}
fn(P₁ | P₂) = fn(P₁) ∪ fn(P₂)
fn(\overline{x}y.P₁) = {x, y} ∪ fn(P₁)
fn(x(y).P₁) = {x} ∪ fn(P₁) \ {y}
fn(if x₁ = x₂ then P₁) = {x₁, x₂} ∪ fn(P₁)
fn(if x₁ ≠ x₂ then P₁) = {x₁, x₂} ∪ fn(P₁),
fn(!P₁) = fn(P₁).
fn(0) = ∅
```

### Definition 8.11 The set of bound names of a process \(P\) is defined inductively by

```
bn((νx)P₁) = bn(P₁) ∪ {x}
bn(P₁ | P₂) = bn(P₁) ∪ bn(P₂)
bn(\overline{x}y.P₁) = bn(P₁)
bn(x(y).P₁) = {y} ∪ bn(P₁)
bn(if x₁ = x₂ then P₁) = bn(P₁)
bn(if x₁ ≠ x₂ then P₁) = bn(P₁)
bn(!P₁) = bn(P₁).
bn(0) = ∅
```

### A moment's thought 8.12 Use the definitions to check that \(e\) is free in \(P\) in (8.1) and that \(a\) is bound.

Note that a name can be both free and bound in the same process! Another example shows this:

$\underline{x(y).(\overline{z}z.\mathbf{0} \mid b(w).\mathbf{0})}_{P_1} \quad \underline{(\nu b)\overline{x}b.\mathbf{0}}_{P_2}.$ (8.2)

Here, the name \(b\) is free in \(P_1\) and bound in \(P_2\); clearly, these two name occurrences should be thought of as referring to different channels. We do not want the following to be the result of a communication on the \(x\)-channel:

$(\overline{b}z.\mathbf{0} \mid b(w).\mathbf{0}),$ (8.3)

since we could then have a communication over the \(b\)-channel.

### A moment's thought 8.13 Why do the definitions of free and bound names tell us that \(b\) is both free and bound?
