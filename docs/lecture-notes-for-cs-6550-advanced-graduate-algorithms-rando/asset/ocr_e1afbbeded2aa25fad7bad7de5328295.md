# Algorithm 19 Munro-Paterson multi-pass algorithm for the SELECTION problem

```
function SELECTIONPASS(stream \(\sigma\), rank \(r\), space parameter \(s\), active interval \([a^-, a^+]\))
   initialize core computation data structure \(\mathcal{C}\) with space parameter \(s\)
   \((m, r, q) \leftarrow (0, 0, 0) \triangleright\) (stream-length, active-length, num-below-active)
   foreach token \(j\) from \(\sigma\) do
     \(m \leftarrow m + 1\)
     if \(j \le a^-\) then \(q \leftarrow q + 1 \triangleright\) token too small: use it to update rank of \(a^-\)
     else if \(a^- < j < a^+\) then \(\triangleright\) active token
       \(m' \leftarrow m' + 1\)
       feed \(j\) to \(\mathcal{C}\)
   if \(m' \le s \lfloor \log m \rfloor\) then
     \(\rho \leftarrow\) output of \(\mathcal{C} \triangleright\) the entire active substream, sorted
     return \(\rho[r - q] \triangleright\) answer found
   else
     \(t \leftarrow \lceil \log(m/s) \rceil \triangleright\) depth of core computed
     feed \(\lceil 2^s / m' \rceil\) copies of "\(+\infty\)" to \(\mathcal{C} \triangleright\) pad stream so number of chunks is power of 2
     \(\rho \leftarrow\) output of \(\mathcal{C}\)
     \(\ell \leftarrow \max \{ j \in [s] : 2^j (i+j-1) + 1 < r - q \}\)
     if \(\ell\) is defined then \(a^- \leftarrow \rho[\ell] \triangleright\) largest element whose max possible rank is too low
     \(h \leftarrow \min \{ j \in [s] : 2^j j > r - q \}\)
     if \(h\) is defined then \(a^+ \leftarrow \rho[h] \triangleright\) smallest element whose min possible rank is too high
     return \((a^-, a^+) \triangleright\) new active interval (answer not found yet)
function SELECTION(stream \(\sigma\), rank \(r\), space-bound \(s\))
   \((a^-, a^+, w) \leftarrow (-\infty, +\infty, \perp) \triangleright\) (active interval, answer)
   while \(w = \perp\) do
     \(z \leftarrow\) SELECTIONPASS(\(\sigma, r, s, a^-, a^+\))
     if \(z\) is a pair then \((a^-, a^+) \leftarrow z\) else \(w \leftarrow z\)
   return \(w\)
```

Let \(\ell_i = \max \{ j \in [s] : 2^j (i+j-1) + 1 < r_i \}\). After the pass, we set \(a^-\) to the \(\ell_i\)th element of the core \(\rho\), i.e., to \(x_{\ell_i}\). Suppose that we are in the typical case, when \(\ell_i\) is defined and \(1 \le \ell_i < s\). By the maximality of \(\ell_i\), the maximum possible rank of \(x_{\ell_i+1}\) (as given by Lemma 11.2.3) is not too low, i.e.,

\(2^{\ell_i} (\ell_i + j - 1) + 1 + 1 \ge r_j.\)

Applying the lower bound in Lemma 11.2.3, we obtain
\(\text{rank}(x_i, \sigma) \ge 2^{\ell_i} \ell_i \ge r_j - 2^{\ell_i} t_i - 1.\)

Analogously, let \(h_i = \min \{ j \in [s] : 2^j j > r_i \}\). We set \(a^+ = x_{h_i}\) after the pass. By the minimality of \(h_i\),

\(2^{h_i} (h_i - 1) \le r_i.\)

Applying the upper bound in Lemma 11.2.3, we obtain
\(\text{rank}(x_i, \sigma) \le 2^{\ell_i} (i + h_i - 1) + 1 \le r_i + 2^{h_i} t_i + 1.\)

Putting these together, the length \(m_{i+1}\) of the active substream for the next pass satisfies

\(m_{i+1} \le \text{rank}(x_i, \sigma) - \text{rank}(x_i; \sigma)\)
\(\le 2(2^{\ell_i} t_i + 1)\)
\(= 2 \left( 2^{\lceil \log(m/s) \rceil} \left\lceil \log \frac{m_i}{s} \right\rceil + 1 \right)\)
\(\le \frac{5 m_i \log m}{s},\) (11.3)