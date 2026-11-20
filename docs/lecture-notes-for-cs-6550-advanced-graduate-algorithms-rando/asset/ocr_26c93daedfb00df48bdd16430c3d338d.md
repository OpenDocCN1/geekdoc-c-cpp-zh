```
Solve vector program (13.5), get vectors \(v_i\)
Draw random vector \(r\)
\(\epsilon \leftarrow \sqrt{\frac{2}{3} \ln \Delta}\)
\(S(\epsilon) \leftarrow \{i \in V : v_i \cdot r \ge \epsilon\}\)
\(S'(\epsilon) \leftarrow \{i \in S(\epsilon) : \forall (i,j) \in E, j \notin S(\epsilon)\}\)
return \(S'(\epsilon)\)
```

# Algorithm 13.2: Algorithm for finding a large independent set in a 3-colorable graph.

its cumulative distribution function be \(\Phi(x) = \int_x^\infty p(s)ds\), and let \(\overline{\Phi}(x) = 1 - \Phi(x) = \int_x^\infty p(s)ds\). We can now start with a simple lemma.

**Lemma 13.6:** For any \(i \in V\), the probability that \(i \in S(\epsilon)\) is \(\overline{\Phi}(\epsilon)\), so that \(E[|S(\epsilon)|] = n\overline{\Phi}(\epsilon)\).

**Proof.** The probability that any \(i \in V\) is in \(S(\epsilon)\) is equal to the probability that \(v_i \cdot r \ge \epsilon\). By Fact 6.5, \(v_i \cdot r\) is normally distributed. By the definition of \(\overline{\Phi}\), the probability that \(v_i \cdot r\) is at least \(\epsilon\) is \(\overline{\Phi}(\epsilon)\).

Now we bound the probability that any vertex is not in \(S'(\epsilon)\) given that it is in \(S(\epsilon)\).

**Lemma 13.7:** The probability that \(i \notin S'(\epsilon)\) given that \(i \in S(\epsilon)\) is at most \(\Delta\overline{\Phi}(\sqrt{3}\epsilon)\).

**Proof.** If \(i \in S(\epsilon)\), then the only reason that \(i\) would not be in \(S'(\epsilon)\) is because some neighbor \(j\) of \(i\) is also in \(S(\epsilon)\). Thus

\(\text{Pr}[i \notin S'(\epsilon) | i \in S(\epsilon)] = \text{Pr}[\exists (i,j) \in E : v_j \cdot r \ge \epsilon | v_i \cdot r \ge \epsilon]\).

Because \(i\) and \(j\) are neighbors, there is an edge \((i,j) \in E\). Thus by the vector program (13.5), \(v_i \cdot v_j = -1/2\). We can write that \(v_j = -\frac{1}{2}v_i + \frac{\sqrt{3}}{2}u\) for a unit vector \(u\) orthogonal to \(v_i\) in the \(v_i\)-\(v_j\) plane (see Figure 13.1). Rewriting in terms of \(u\), we have \(u = \frac{2}{\sqrt{3}}(\frac{1}{2}v_i + v_j)\). Then if \(v_i \cdot r \ge \epsilon\) and \(v_j \cdot r \ge \epsilon\), this implies that \(u \cdot r \ge \frac{2}{\sqrt{3}}(\epsilon + \frac{1}{2}\epsilon) = \sqrt{3}\epsilon\). Since \(u\) is orthogonal to \(v_i\), by Fact 6.5, \(u \cdot r\) is normally distributed and independent of \(v_i \cdot r\). Thus given that \(v_i \cdot r \ge \epsilon\), the probability that \(v_j \cdot r \ge \epsilon\) is at most the probability that the independent, normally distributed random variable \(u \cdot r \ge \sqrt{3}\epsilon\), which happens with probability \(\overline{\Phi}(\sqrt{3}\epsilon)\). Thus \(\text{Pr}[v_j \cdot r \ge \epsilon | v_i \cdot r \ge \epsilon] \le \overline{\Phi}(\sqrt{3}\epsilon)\). Since \(i\) has at most \(\Delta\) neighbors, we have that

\(\text{Pr}[\exists (i,j) \in E : v_j \cdot r \ge \epsilon | v_i \cdot r \ge \epsilon] \le \sum_{j:(i,j) \in E} \text{Pr}[v_j \cdot r \ge \epsilon | v_i \cdot r \ge \epsilon] \le \Delta \overline{\Phi}(\sqrt{3}\epsilon)\),

and we are done.

Now if we can set \(\epsilon\) so that \(\overline{\Phi}(\sqrt{3}\epsilon)\) is at most \(\frac{1}{2\Delta}\), then the probability that \(i \notin S'(\epsilon)\) given that \(i \in S(\epsilon)\) is at most \(1/2\), which implies that the expected size of \(S'(\epsilon)\) will be at least half the expected size of \(S(\epsilon)\), or at least \(\frac{n}{2}\overline{\Phi}(\epsilon)\). To determine an \(\epsilon\) that gives this probability and a large independent set, we use the following bounds on \(\overline{\Phi}\).

**Lemma 13.8:** For \(x > 0\),

\(\frac{x}{1+x^2}p(x) \le \overline{\Phi}(x) \le \frac{1}{x}p(x)\).