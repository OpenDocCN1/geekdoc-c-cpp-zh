# ## 11.3 The Munro–Paterson Algorithm

We are ready to describe an algorithm for SELECTION. This algorithm uses multiple passes (two or more) over the input stream. The computation inside each pass is interesting and elegant, though it is not so easy to describe in pseudocode. The post-processing logic after each pass is also nontrivial.

# ### 11.3.1 Computing a Core

Having introduced the important idea of a core, the next key insight is that Definition 11.2.2 actually allows for a small-space streaming computation of a core in a single pass.

**Theorem 11.3.1.** _There is a one-pass streaming algorithm that, given an input stream_ \(\sigma'\) _of length_ \(m' = 2^t s\) _(for integers t and s) consisting of distinct tokens from_ \([n]\)_, computes the t-core_ \(\mathcal{C}_t(\sigma')\) _using_ \(O(s\log(m'/s)\log n)\) _bits of space._

_Proof sketch._ Buffer each contiguous chunk of _s_ elements of \(\sigma'\). When the buffer fills up, send its contents up the recursion tree and flush the buffer. We will have at most one buffer worth of elements per level of recursion and there are \(t + 1 = O(\log(m'/s))\) levels.

[ *** Insert picture of binary tree showing core computation recursion *** ]

# ### 11.3.2 Utilizing a Core

The Munro–Paterson algorithm uses _p_ such passes and operates in space \(O(m^{1/p}\log^{2-2/p} m \log n)\). Each pass has a corresponding _active interval_: a possibly infinite open interval \((a^-, a^+)\). Tokens in the input stream that lie in the active interval are the _active tokens_ and they form a substream of the input stream \(\sigma\) called the _active substream_ for this pass. The pass computes a core sequence of this active substream \(\tau\) using the algorithm given by Theorem 11.3.1, and does some post-processing to update the active interval, maintaining the invariant

\(a^- < w_r < a^+,\) (11.2)

where _w<sub>r</sub>_ is the rank-_r_ element of \(\mathbf{w} := \text{sort}(\sigma)\) that we seek. Initially, we set \(a^- = -\infty\) and \(a^+ = +\infty\). During a pass, we ignore inactive tokens except to compute \(q := \text{rank}(a^-; \sigma)\); clearly, _w<sub>r</sub>_ is the (_r_-_q_)-th element of the active substream \(\tau\). We compute the _r_-core of \(\tau\), for a suitable integer _t_. Then, based on the approximate ranks of elements in this core (as given by Lemma 11.2.3), we compute a new active interval that is a subinterval of the one we started with.

The precise logic used in a pass and for determining when to stop making passes is given in pseudocode form in Algorithm 19. This precision comes at the cost of simplicity, so for a full understanding of the pseudocode, it may be necessary to study the analysis that follows.

Suppose that the invariant in eq. (11.2) indeed holds at the start of each pass. Examining Algorithm 19, it is clear that when the algorithm returns its final answer, it does so having stored all elements of the active substream, and therefore this answer is correct. Further, the logic of lines 18 and 20, together with the rank bounds in Lemma 11.2.3, goes to show that the invariant is correctly maintained.

# ### 11.3.3 Analysis: Pass/Space Tradeoff

It remains to analyze the number of passes over \(\sigma\) made by Algorithm 19.

Consider the _i_th pass over the stream (i.e., the _i_th call to SELECTIONPASS) and suppose that this isn’t the final pass (i.e., the condition tested in line 10 fails). Suppose this pass computes a _t_-core of a stream consisting of the active substream \(\tau_i\)—which has length _m_<sub>_i_-1</sub> padded up with some number of "+\infty" tokens so that the core computation happens on a stream of length 2_<sup>t</sup>s_. Let \(\tau = (x_1, \dots, x_k)\) be the core. Suppose that the desired answer _w<sub>r</sub>_ is the _r<sub>i</sub>_th element of the active substream, i.e., \(r_i = r - \text{rank}(a^-; \sigma)\). Notice that _r<sub>i</sub>_ is computed as the value _r_-_q_ in Algorithm 19.