

## 部分坍缩

While it is clear that \( e_1 \equiv_1 e_2 \) implies \( e_1 \equiv_2 e_2 \wedge e_1 \equiv_3 e_2 \), the other directions are not obvious.

Agha, Mason, Smith, and Talcott (Agha et al., 1997) proved that \( e_1 \equiv_2 e_2 \) implies \( e_1 \equiv_1 e_2 \) under the assumption of fairness. This effectively collapses testing and must equivalences into one. That is, \( e_1 \equiv_1 e_2 \Longleftrightarrow e_1 \equiv_2 e_2 \). Agha et al. (1997) also shows that \( e_1 \equiv_3 e_2 \) does not imply \( e_1 \equiv_1 e_2 \).

## 4.4 常见示例

### 4.4.1 Actor 语言中的引用单元

A reference cell, described in section 1.4.1, can be encoded in the actor language as follows:

```
cell = rec λb.λc.λm.
  if (get?(m),
    seq( send(cust(m), c),
      ready(b(c))),
    if (set?(m),
      ready(b(contents(m))),
      ready(b(c)))))
```

A client of the cell can be encoded as follows:

```
let a = new(cell(0)) in seq( send(a, mkset(7)),
  send(a, mkget(2)),
  send(a, mkget(c)))
```

A new reference cell actor a is created and three messages are sent to the cell where mkset and mkget create appropriate pairs representing set and get messages. Actor c will receive a message containing either 0, 2 or 7, depending on the order of message arrival at a.

The auxiliary functions mkset, mkget, get?, set?, cust, and contents can be defined in terms of booleans and the actor language pairing primitives (pr, ispr?, 1st, 2nd) as follows:

```
mkset = λc.pr(true, c)
mkget = λn.pr(false, n)
get? = λm.if(ispr?(m), 1st(m), false)
set? = λm.if(ispr?(m), not(1st(m)), false)
cust = λm.if(ispr?(m), 2nd(m), nil)
contents = λm.if(ispr?(m), 2nd(m), nil)
```

### 4.4.2 Actor 语言中的互斥

The mutual exclusion problem, described in section 1.4.2, can be solved by using a semaphore, as follows:

```
sem = rec(λb.λh.λm,
    if get?(m),
        if (h = nil,
            seq(send(cust(m),true),
                ready(b(cust(m)))),
            seq(send(cust(m),false),
                ready(b(h))),
        if release?(m),
            ready(b(nil)),
            ready(b(b)))))
```

The semaphore contains state that represents who currently holds access to the shared resource, or nil if the resource is available. The semaphore replies true to the customer requesting access if allowed, and false otherwise.

A customer that keeps trying to get access to the shared resource may be encoded as follows:

```
customer = rec(λb.λself.λs.λm.
    seq(if (m,
        seq(s, <critical code>,
            send(s, mkrelease())),
        send(s,mkget(self))),
    ready(b(self(s)))))
```

Two actors a and a' that mutually exclude each other during the critical code sections can be written as:

```
letrec s = new(sem(nil)),
    a = new(customer(a)(s)),
    a' = new(customer(a')(s)) in seq(send(a, false),
        send(a', false))
```

Auxiliary functions get?, release?, cust, mkget, and mkrelease can be written in terms of the actor language pairing primitives.

### 4.4.3 Actor 语言中的哲学家就餐问题

The dining philosophers problem, described in section 1.4.3, can be encoded in the actor language as follows:

```
phil = rec \b.l.\l.r.\self.\sticks.\m.
  if (picked?(m),
    if (eq?(sticks, 0),
      ready(b(l)(r)(self)(1)),
      seq(send(l, mrelease(self)),
        send(r, mrelease(self)),
        ready(b(l)(r)(self)(2)))),
    if (released?(m),
      if (eq?(sticks, 2),
        ready(b(l)(r)(self)(1)),
        seq(send(l, mpickup(self)),
          send(r, mpickup(self)),
          ready(b(l)(r)(self)(0)))),
      ready(b(l)(r)(self)(sticks))))
```

```
chopstick = rec \b.l.\h.w.\m.
  if (pickup?(m),
    if (eq?(b,nil),
      seq(send(getphil(m), mkpicked()),
        ready(b(getphil(m))(nil)),
        ready(b(b)(getphil(m)))),
    if (release?(m),
      seq(send(getphil(m), mreleased()),
        if (eq?(w,nil),
          ready(b(nil)(nil)),
          seq(send(w, mpicked()),
            ready(b(w)(nil)))),
        ready(b(h)(w)))))
```

A philosopher is an actor containing as internal state: its own behavior b; left and right chopsticks, l and r; a reference to its own name, self; and the number of chopsticks it currently holds, sticks. On receipt of a picked? message m, it checks whether it has any chopsticks. If not, it changes its internal state to now hold one chopstick. If it already has a chopstick, it is receiving the second one, thus it can eat and release its chopsticks by sending each of them a message mrelease(self). On receipt of a released? message m, it decreases its number of chopsticks, and if it only had one, it can think and attempt to pick up the left and right chopsticks again by sending them messages mpickup(self); the philosopher becomes ready to accept new messages with changes to its internal state to hold no chopsticks. On receipt of a different type of message, the philosopher ignores it (ready(b(l)(r)(self)(sticks))).

A chopstick is an actor containing as internal state: its own behavior b, a holding philosopher h, and a waiting philosopher w. On receipt of a message m, it checks whether it is a pick up message, a release message, or neither of these. If it is a pick up message, it checks whether a philosopher already holds the chopstick(eq?(b, h, nil)). If not, it sends a message to the philosopher attempting to pick it up (acknowledging it is the new chopstick holder) and changes its internal state accordingly. If a philosopher already holds the chopstick, it saves the waiting philosopher in its internal state. If it is a release message, it sends an acknowledgement to the philosopher releasing the chopstick, and checks whether any philosopher is waiting for the chopstick (eq?(w, nil)). If so, it sends a message to the waiting philosopher (acknowledging it is the new chopstick holder) and changes its internal state accordingly. If not, it becomes available (and ready to be picked up). On receipt of a different type of message (not a pick up or a release message), the chopstick ignores it (ready(b(h)(w))).

A table with two philosophers and two chopsticks can be modeled as follows:

```
letrec c0 = new(chopstick(nil)(nil)),
       c1 = new(chopstick(nil)(nil)),
       p0 = new(phil(c0)(c1)(p0)()),
       p1 = new(phil(c1)(c0)(p1)(0)) in e
```

where e is defined as:

```
e = seq(send(c0,mkpickup(p0)),
        send(c1,mkpickup(p0)),
        send(c0,mkpickup(p1)),
        send(c1,mkpickup(p1)))
```

To complete this example, we need to provide the auxiliary definitions:

```
mkpicked() = true
mkreleased() = false
mkpickup = λp.pr(true,p)
mkrelease = λp.pr(false,p)
pickup? = λm.(ispr?(m),1st(m),false)
release? = λm.(ispr?(m),not(1st(m)),false)
picked? = λm.eq?(m,true)
released? = λm.eq?(m,false)
getphil = λm.(ispr?(m),2nd(m),nil)
```

## 4.5 讨论与进一步阅读

The π calculus presented in chapter 3 as well as other process algebras (such as CCS and CSP) take synchronous communication as the most primitive form of communication. In contrast, the actor model assumes asynchronous communication as the most primitive one. In the π calculus, channels explicitly model the interprocess communication medium. Multiple processes can share a channel, potentially causing unexpected interference, whereby two processes can be listening on the same channel. In contrast, actors have unique identities used for communication that can still be passed around to dynamically change the communication topology, but that do not cause potential interference, since all messages directed to an actor eventually reach it.

This chapter followed closely the thorough presentation of the actor model by Agha, Mason, Smith, and Talcott (Agha et al., 1997). We used a very similar actor language syntax, semantics, and borrowed several examples from the referred article. Following are key differences for the interested reader.

Agha et al.'s language uses become as an actor primitive rather than our ready primitive. The key difference is that become creates a new anonymous actor to carry out the rest of the computation (represented by the reduction context surrounding the become primitive) and makes the actor in focus immediately ready to receive new messages. In contrast, our ready semantics discards the rest of the computation (it assumes that code after ready is dead, which is not an issue if ready always appears in tail form position). The advantage of our semantics is that it resembles more closely practical actor language implementations, where new actor creation is expensive and should be avoided if unnecessary. It also resembles more closely actor languages that extend object-oriented programming languages, where messages are modeled as potential method invocations (see chapter 9).

Agha et al.'s language uses letactor as syntactic sugar over actor primitives newadr and inithbe for actor creation. In our presentation, we chose to use a new primitive actor expression that creates an actor and returns its (fresh) address. We combine it with a letrec construct to enable an actor to be initialized with its own address. Once again, the advantage of new over letactor/newadr/inithbe is that it is easier to understand the model, and it more closely resembles practical language implementations where (extended and modified) objects are used to model actors.

Agha et al.'s presentation discusses composability of actor configurations. To this extent, it presents configurations as explicitly including an interface with their surrounding environment, modeled by a set of receptionists, and a set of external actors. However, the composition of two configurations is only allowed if their internal actor names do not collapse, that is, there is no operation equivalent to α-renaming in the λ or π calculi. In part, this is due to the nonlocal effect of such an operation (an actor name may have been exported to other configurations), however, it should be possible for nonreceptionist actors to perform α-renaming. For the purpose of simplicity and ease of understanding, we chose not to include composability in this chapter's presentation, and rather defer our presentation to section 7.3.2.

Agha et al. distinguish values from communicable values with the specific purpose to disallow an actor to modify another actor's behavior, as shown in the following sequence:

