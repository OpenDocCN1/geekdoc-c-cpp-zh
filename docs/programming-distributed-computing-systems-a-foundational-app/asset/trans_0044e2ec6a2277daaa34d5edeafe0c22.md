

tt![b] can then be used as an abbreviation for the expression b?[t f] = t![]. One more refinement in the above definition is that f is not used in tt and t is not used in ff, so we can use a wildcard pattern, as follows:

```
def tt[b:Boolean] = b?[t _] = t![]
and ff[b:Boolean] = b?[_ f] = f![]
```

Finally, declarations can be written without enclosing parentheses, and in such cases, any declared variables are bound in all the remaining clauses of the program. That is, Dec1 ... Decn run Proc is translated into run (Dec1 ... Decn, Proc).

Thus, the full Pict program after defining a testing procedure follows:

```
type Boolean = ^([] ^ [])
```

```
def tt[b:Boolean] = b?[t _] = t![]
and ff[b:Boolean] = b?[_ f] = f![]
```

```
def test[b:Boolean] =
(new t:[] new f:[]
(b![t f]
|t?[] = print!"True"
|f?[] = print!"False"))
```

```
new b:Boolean
run (ff![b]
|test![b])
```

## 8.1.2 分布式和移动系统编程

While Pict can be used to encode concurrent programs, it cannot directly be used to encode distributed or mobile processes, since the implementation of processes and their composition is not distributed. We use the Nomadic Pict programming language, an extension of Pict, to illustrate distributed and mobile systems programming with the π calculus. Nomadic Pict incorporates two main abstractions: sites and agents. Sites denote locations where agents execute. Agents can migrate between sites and an agent’s execution is modeled as a Pict process. Channels belong to specific agents.

Nomadic Pict is designed with two levels of communication: location-dependent and location-independent. Higher-level location-independent communication can be translated into lower-level location-dependent communication in many ways obtaining different properties in terms of performance and fault tolerance.

```
Proc ::= ...
   | Ag
```

```
Ag ::
   agent Id1 = Proc1 and ... and Idn = Proc_n in Proc
   | migrate to Val Proc
   | iflocal <Val> Val ! Val then Proc else Proc
   | wait Val ? Abs timeout Val -> Proc
   | terminate
```

### 图 8.3
Nomadic Pict 语法扩展。

```
<a>c!v \triangleq iflocal <a>c!v then () else ()
<a@s>c!v \triangleq agent _ = migrate to s <a>c!v in ()
c@a|v \triangleq location-independent output to channel c at agent a
```

### 图 8.4
Nomadic Pict 低级和高级通信。

Figure 8.3 illustrates the syntax of the low-level language. Processes are extended to include agents which can be created locally and referred to by a name, as well as migrated to sites. Communication with a local agent is modeled by sending a value over a channel of the agent. Local communication can be tried, and alternative processes may execute if it is successful or if it fails. Waiting for an input on a channel may time out, after which a separate process may execute. Syntactic sugar may be used for local and remote communication as illustrated in figure 8.4. Notice that the first two forms fail silently if the agent a is not located in the expected local site or site s respectively. A higher-level location-independent communication is used to encode communication irrespective of the current location or migration patterns of an agent.

### 示例 8.1
An applet server can be encoded in Nomadic Pict as follows:

```
getApplet ?* [a s] =
   agent b =
      migrate to s
      ( ack@a!b | ... )
   in ()
```

The applet server receives a requesting agent a and its site s, representing a web client and its location respectively. For each request, it creates the applet, which is a new agent named b, whose behavior is to migrate to the site s, acknowledge its presence by sending its name to the requesting agent a, and in parallel execute its code (denoted as "...").

## 8.2 Pict 编程语言操作语义

To formally specify the behavior of Pict programs, we first describe a structural congruence that equates processes based on their syntactic structure: for example, the order of evaluation of the processes in a parallel composition is not significant. Then, we define a reduction relation that models how computation evolves.

## 8.2.1 结构一致性

Even though defining a structural congruence is not absolutely necessary, it simplifies the reduction relation by allowing to consider only one rule for expressions which are syntactically equivalent. For example, both (c!a | c?x=print "done!") and (c?x=print "done!" | c!a) behave the same. Since they are structurally congruent, only the reduction rule for one of the two must be specified.

```
((e1 | e2) | e3) ≡ (e1 | (e2 | e3)) (STR-ASSOC)
(e1 | e2) ≡ (e2 | e1) (STR-COMM)
(e | ()) ≡ e (STR-NULL)

bv(d1) ∩ fv(e2) = ∅
((d e1) | e2) ≡ (d (e1 | e2)) (STR-EXTRUDE)

bv(d1) ∩ fv(d2) = ∅ bv(d2) ∩ fv(d1) = ∅
(d1 (d2 e)) ≡ (d2 (d1 e)) (STR-SWAPDEC)

{x1,...,xm} ∩ {xm+1,...,xn} = ∅ (STR-COALESCE)

(fv(a1) U ... U fv(am)) ∩ (xm+1,...,xn) = ∅
(def x1 a1 ... and xm am (def xm+1 am+1 ... and xn an e)) ≡
(def x1 a1 ... and xm am and xm+1 am+1 ... and xn an e)
```

### 图 8.5
Pict 结构一致性规则。

Figure 8.5 shows the structural congruence rules for Pict. The first three rules specify that parallel composition is associative, commutative, and its identity is the empty process (). The (STR-EXTRUDE) rule specifies scope extrusion. This allows for a channel name to exit its scope if written on an outside channel. An example follows:

```
((new c; ^[] a!c) | a?x = print!"done"))
```

Because of structural congruence, this expression is equivalent to:

```
(new c; ^[] (a!c | a?x = print!"done")),
```

which can then evolve after a communication over channel a. We say that the scope of channel c has been extruded to include the process a?x = print!"done".

Finally, the rules (STR-SWAPDEC) and (STR-COALESCE) enable the swapping and the merging of adjacent declarations, as long as naming conflicts are first resolved. Pict uses alpha-renaming of bound variables introduced in new declarations to ensure that names are always different.

## 8.2.2 并发执行的操作语义

### 模式匹配

When a pattern p is matched by a value v, the result is a substitution sigma = {v/p}, defined as follows:

```
{v/x;tt} = {v/x}
{v/_;tt} = {}
{v/(xt@ep)} = {v/x} U {v/p}
{[l1 v1 ... ln vn ...]/[l1 p1 ... ln pn]} = {v1/p1} U ... U {vn/pn}.
```

If v and p do not have the same structure, then sigma is undefined.

### 约简关系

Figure 8.6 specifies the reduction relation that enables Pict expressions to evolve. The notation e -> e' denotes that e can evolve to e'. The (RED-COMM) rule specifies interprocess communication over channel x where the output value v matches the input pattern p. The process evolves as the expression e where any occurrences of p are substituted by v. The (RED-DEF) rule specifies process definition invocation, where the value v is sent over the defined channel x_i whose input pattern p_i matches v. The process invocation expression x_i!v is substituted for the definition body e_i with the appropriate substitution sigma = {v/p_i} applied. The rules (RED-IF-T/F) specify the behavior of the conditional statement. The rules (RED-DEC) and (RED-PRL) enable reductions under declarations or parallel compositions.

```
{v/p} defined
(x!v | x?p = e) -> e{v/p} (RED-COMM)
{v/p} defined (RED-DEF)
(def x1 p1 = e1 ... and xn pn = en (x!v | e)) ->
(def x1 p1 = e1 ... and xn pn = en (e{v/p1} | e))
if true then e1 else e2 -> e1 (RED-IF-T)
if false then e1 else e2 -> e2 (RED-IF-F)
e -> e' (RED-DEC)
(d e) -> (d' e)
e1 -> e1' (RED-PRL)
(e1 | e2) -> (e1' | e2)
e1 == e1' (RED-STR)
e1 -> e2 e2 == e2'
e1' -> e2
```

### 图 8.6
Pict 操作语义。

Finally, the rule (RED-STR) formalizes the intuition that structurally congruent processes are equivalent from an operational semantics perspective.

## 8.2.3 分布式和移动性的操作语义

The operational semantics for Nomadic Pict extends the reduction relation of the Pict operational semantics by considering configurations of the form Γ ⊢ lp, where Γ represents a typing context, and lp represents a located process. A located process e@s denotes that process e is executing at agent a. The judgment Γ ⊢ a@s means that agent a is located at site s according to the type context Γ.

The agent expressions are given a reduction semantics as illustrated in figure 8.7. The (RED-AGNT) rule specifies the creation of a new agent named b at the same site s as the creating agent a. Agent a executes e2 while agent b executes e1. The name b is bound both in e1 and e2. The (RED-MIGR) rule specifies the migration of agent a to site s and its subsequent execution of expression e. The (RED-PICT) rule specifies internal computation within an agent a. It subsumes the concurrent execution of processes for Pict specified in figure 8.6. In particular, interprocess communication via a channel ((RED-COMM) rule) can only occur if the writing and reading processes are located at the same agent a. The last two rules, (RED-SNDS) and (RED-SNDF), respectively specify local communication when both agents a and b are co-located, case in which it is successful, and when they are not, case in which it fails. Sewell et al. (2010) does not specify formally a semantics for the wait and terminate primitives.

