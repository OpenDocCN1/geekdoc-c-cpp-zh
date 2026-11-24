If $b \in \text{fn}(P)$ in expression 3.1, we can $\alpha$-convert $b$ in $(v b)\bar{a}b.Q$ to $b'$, where $b' \notin \text{fn}(P)$ and subsequently apply the scope extension law and a communication over channel $a$, resulting in the following expression:

$(v b')(P\{b'/x\} \mid Q\{b'/b\})$.

For example, consider expression 3.1 where $P$ is $\bar{b}x.0$ and $Q$ is 0:

$a(x).\bar{b}x.0 \mid (v b)\bar{a}b.0$.

We cannot directly apply the scope extension law, since $b$ appears *free* in $P$. However, we can $\alpha$-convert the expression by replacing bound occurrences of $b$ to $d$ in the subexpression $(v b)\bar{a}b.0$, resulting in the structurally congruent expression

+   $a(x).\bar{b}x.0 \mid (v d)\bar{a}d.0$  
+   \(\equiv (vd)(a(x).\bar{b}x.0 \mid \bar{a}d.0)\)  
+   \(\longrightarrow^\tau (vd)(\bar{b}d.0 \mid 0)\)  
+   \(\equiv (vd)(\bar{b}d.0).\)

Notice that we use $\longrightarrow^\tau$ to represent an evolution of the $\pi$ calculus expression without any input from the environment. The final expression can be interpreted as a process that creates a new channel name, $d$, and sends $d$ over channel $b$.

To illustrate process declarations and invocations, consider the following *executor* example:

$\text{Exec}(x) \triangleq x(y).\bar{y}.$ (3.2)

$\text{A}(x) \triangleq (v z)(\bar{x}z \mid z.P).$ (3.3)

Notice that we use $\bar{x}z$ to denote the process $\bar{x}z.0$. We will also use $a(x)$ to denote the process $a(x).0$. Also notice that we use $a$ and $\bar{a}$ to denote reading and writing on channel $a$, where the actual value being written and read is unimportant (i.e., it does not appear *free* in the scope of the reading process). What matters is that there is a communication over the channel, signaling synchronization or coordination between processes. That is, $a.P \mid \bar{a}Q \longrightarrow P \mid Q$. Assuming that $z \notin \text{fn}(P)$, the process $\text{A}(x)$ will behave as $P$ when composed with $\text{Exec}(x)$. 

Another useful process declaration enables recursive and nonterminating programs to be modeled:

$!P \triangleq P \mid !P.$

For example, a process, $P$, that can indefinitely receive values on channel $a$ can be modeled in the $\pi$ calculus as:

$P = !a(x).$