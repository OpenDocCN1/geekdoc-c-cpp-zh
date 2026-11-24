
```
behavior Calendar implements ActorService{
 Appointment[] getAppointments(){
 ...
 }
 ...
 }
```

The ActorService empty interface is used to annotate behaviors whose instances are not to be garbage collected. The reason is that it is possible to create references to instances of behaviors implementing this interface from their UANs.

A calendar instance can be created as follows:

```
Calendar myCalendar = new Calendar() at (uan, host);
```

uan represents the unique name of the calendar actor, which has Uniform Resource Identifier (URI) syntax, for example: uan://wcl.cs.rpi.edu/cvarela/calendar, and the host represents the initial location of this actor, which is typically a string with a Domain Name System (DNS) domain name optionally followed by a listening port, for example `a.wcl.cs.rpi.edu:4040`. The naming service (in this example, a daemon running at wcl.cs.rpi.edu and listening on default port 3030) is in charge of checking for uniqueness of the UAN and rejects registration of actors with already existing UANs.

Any SALSA program can now obtain references to this universal actor and send messages to it, in the following manner:

```
Calendar calendar = reference uan;
token appointments = calendar <- getAppointments();
```

Notice that the calendar actor can be migrated at any point to another theater by sending it a migrate message:

```
calendar <- migrate(newHost);
```

## Example 9.1 An applet server can be encoded in SALSA as follows:

```
behavior Applet (...)
Applet getApplet(String uan, String host){
 return new Applet() at (uan, host);
 }
```

For each request, the applet server first creates a new applet actor with the given universal actor name at the given remote host, and then returns its reference to the applet client.

## 9.2 SALSA Programming Language Operational Semantics

To define the operational semantics of the SALSA programming language, we follow an approach similar to the one presented in section 4.2 for the AMST language (Agha et al., 1997). Since AMST has a functional programming core based on the λ calculus and SALSA has an object-oriented core, we need to define an appropriate semantic model for the object-oriented core of SALSA, which is based on Java’s. Similarly to FeatherWeight Java (Igarashi et al., 2001), we need to find a subset of SALSA that allows us to abstract over the sequential object-oriented core and focus on the concurrent actor semantics.

In section 9.2.1, we introduce FeatherWeight SALSA (FS), the SALSA language “kernel”, a subset of the full language that we will use to formalize its operational semantics. Section 9.2.2 goes over the FS language’s full syntax, and section 9.2.3 specifies its semantics as a set of labeled translation rules from actor configurations to actor configurations specifying valid computations. Section 9.2.4 illustrates how SALSA’s main linguistic abstractions (i.e., token-passing continuations, first-class continuations, and join blocks) are translated into FS code. This translation from the full language to the kernel language allows us to specify the full language’s semantics with less syntax and complexity, following an approach similar to the one used by Roy and Haridi (2004) with the Oz programming language. Section 9.2.5 extends FS to model SALSA’s abstractions for distribution and mobility. The Mobile FS (MFS) language extension incorporates key SALSA language constructs including universal actors with names (UAN) and locations (UAL), remote actor creation, transparent communication, and actor migration. Finally, section 9.2.6 discusses the fairness requirements of the SALSA language. Concurrent, distributed, and mobile systems’ evolution over time can be followed by applying the rules specified in the operational semantics in a manner consistent with fairness.

### 9.2.1 FeatherWeight SALSA

#### 9.2.1.1 Introduction

The abbreviated syntax of FeatherWeight SALSA (FS) is illustrated in figure 9.6. P denotes behavior definitions. A behavior B includes typed state variables, a constructor, and zero or more message handlers. A constructor κ is restricted syntactically to receive all the actor’s state variables and initialize them. A message handler m can receive zero or more typed arguments, and it is syntactically restricted to perform the following operations: (1) update all the actor’s state variables, (2) asynchronously send messages optionally declaring tokens to refer to the future returned values and optionally waiting for these tokens, and (3) become ready to process the next message updating the token corresponding to the current message. An expression

```
P ::= behavior B (B [F; K M])                                  Behavior
K ::= B (B [F]) (this.F = F;)                                  Constructor
M ::= E m (B [X]) (F = E;                                      Msg handler
    token E = E<=m(E):waitfor(E);
    return E;)
e ::= x | F | t | self | new B(E)                              Expression
```

Figure 9.6 FeatherWeight SALSA: Abbreviated syntax.

e may refer to an actual argument passed to a message handler, a field in the actor's state variables, a token to be assigned in the future upon asynchronous message processing, a reference to the actor itself, or an actor creation, which takes the actor's behavior, its initial state, and returns the newly created actor's fresh name. Notice that we use the notation E to represent the possibly empty sequence of arguments e1, ..., en, we use B [F] to represent the possibly empty sequence of declarations B1 F1; ...; Bn Fn;, we use B [F] to represent the possibly empty sequence of method handlers M1 ... Mn, we use B [E] to represent the possibly empty sequence of formal arguments B1 F1; ...; Bn Fn; (similarly with B [X]), we use this.F = E; to represent the possibly empty sequence of field initializations this.F1 = F1; ...; this.Fn = Fn; (similarly with E = E;), and we use token E = E<=m(E): waitfor(E); to represent the possibly empty sequence of asynchronous message sends token T1 = E1<=m1(E1): ...; waitfor(T1); ...; token Tk = Ek<=mk(Ek): ...; waitfor(Tk); ...; Message properties are optional, i.e., token Tj = E<=m(Ej): ...; waitfor(); can simply be written token Tj = E<=m(Ej); ...; Named tokens are also optional, i.e., token Tj = E<=m(E1, ..., Em); can simply be written E<=m(E1, ..., Em); if token Tj is not used, and messages to the actor itself can omit the target, i.e., self <= m(E1, ..., Em); can simply be written m(E1, ..., Em);. We also assume that sequences of actor state variables, parameter names, and message names contain no duplicate names.

Let us consider the ticker example in FS as illustrated in figure 9.7. Notice the syntactic restrictions on the constructor and message handlers. The ticker can be created and started by another actor's message handler in FS as follows:

```
new Ticker(0) <- tick();
```

#### 9.2.1.2 Actor Configurations

Actor configurations model concurrent system components, frozen in time, as viewed by an idealized observer. An actor configuration is composed of:

```
behavior Ticker({
    int n;
    Ticker(int n) {
        this.n = n;
    }
    void tick() {
        n = n+1;
        self <- tick();
        return null;
    }
    int time() {
        n = n;
        return n;
    }
})
```

Figure 9.7 Ticker example in FeatherWeight SALSA.

- a set of individually named actors,
- messages en route, and
- a behavior table that includes all actor behavior definitions.

An actor configuration, denoted \(\alpha \parallel \mu \parallel \beta\) contains an actor map, \(\alpha\), which is a function mapping actor names to actor states including its behavior name, its state, and currently executing expression if any; a multiset of messages, \(\mu\); and a behavior table, \(\beta\), which is a function mapping behavior names B to behavior definitions P. We may omit the behavior table when clear from context, and denote an actor configuration simply as \(\alpha \parallel \mu\). An actor with behavior B and state \(\bar{v}\) ready to process a message is denoted as \(B(\bar{v})\), and an actor with behavior B processing a message is denoted as \(B(\bar{v}) : e\), where \(\bar{e}\) represents the current actor's state, and \(e\) the currently executing actor expression. A message to actor named \(a\) to execute message handler \(m\) with arguments \(\bar{v}\) is denoted as \((a \Leftarrow m(\bar{v}))\).

The ticker example computation can be modeled with actor configurations as follows!

```
\(\vartheta, [E_0() : \text{new Ticker}(0) \leftarrow \text{tick}() \downarrow]_{l_0} \parallel \emptyset \parallel \beta\)
\(= \vartheta, [\text{R}_0 \triangleright \text{new Ticker}(0) \downarrow]_{l_0} \parallel \emptyset \parallel \beta\)
\(\xrightarrow{\text{[new]}} \vartheta, [\text{R}_0 \triangleright a \downarrow]_{l_0}, [\text{Ticker}(0)]_a \parallel \emptyset \parallel \beta\)
\(= \vartheta, [\text{R}_1 \triangleright a \leftarrow \text{tick}() \downarrow]_{l_0}, [\text{Ticker}(0)]_a \parallel \emptyset \parallel \beta\)
```
