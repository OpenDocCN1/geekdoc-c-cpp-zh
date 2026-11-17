
### 7.6.2 Statistical noise

In a classification problem, the noise can be on the labels: some positive examples are wrongfully labelled as negative, whereas on the contrary some strings that should be in \(S_-\) are labelled as if they belonged to \(S_+\).

There are very few results in this setting. On the negative side it is known that even if only a very small fraction of strings of length at most 2n + 1 are missing, the problem of finding the correct DFA with n states is NP-hard. So obviously this is a strong indication of the hardness of working with wrongly labelled strings.

On the positive side there have been attempts, with techniques from artificial intelligence, to solve the problem with varying quantities of noise. One alternative then is, in the state-merging algorithms, to allow a merge when the quantity of errors made is under a certain threshold.

Statistical noise corresponds to the case where either the strings can appear randomly or the labels can be wrong, depending on some distribution. In the case of noise over the labels it is essential to deal with permanent noise. Otherwise, re-sampling tends to solve the problem. Again, one of the difficulties concerns the classes of language: if the languages offer no robustness to noise, then learning is going to be hard. The better chances are with classes that are topologically sound, like balls of strings.

### 7.6.3 Learning the noise model

Noise over strings is very often modelled by using the edit distance, the parameters of which are supposed to reflect how close one symbol is to another. Indeed there are many reasons to suggest that the weights between the symbols are not equal, but then the question of obtaining the cost matrix is posed.

If we are given this cost matrix, the noise model can also be used for parsing. The different parsers proposed in Chapters 4 and 5 can be adapted in order to parse taking the distance into account. This allows us to define alternative languages: the sets of all strings at distance at most k, called balls of strings. In the probabilistic case, the distance allows us to smooth the language model.

But how do we get hold of this cost matrix? There may be some hope with heuristics, but there is another way around the problem: instead of learning the weights, learn probabilities! The idea is to suppose that the noise model is given by a probabilistic transducer (transducers are studied in Chapter 18). The transducer is then used by feeding a first string as input and parsing in a probabilistic way, with possibly different outputs. The weights can be learnt in such a way as to define the probability that string w is rewritten into string w'.

The setting is important, with a certain number of interesting questions that deserve attention:

- How well suited is the best transducer to model non-probabilistic edit noise?
- How do we get hold of learning pairs? Can we simulate these from data that are noisy in all cases?
- A transducer can also handle the fact that the edit weights can have different values at the beginning or at the end of a string. Therefore, learning transducers (see Chapter 18 for some ideas) is an alternative approach.

## 7.7 Exercises

- 7.1 What conditions should the presentation function \(\phi\) meet when learning from counter-examples only?

- 7.2 What conditions should the presentation function \(\phi\) meet when learning from substrings only?

- 7.3 Consider learning by prefixes as proposed in Example 7.2.1 (page 148). Show that the same string can appear both as positive and as negative. Propose a limitation over the class of languages in order to avoid this problem.

- 7.4 Prove that if there can be two presentations that in the limit give the same language but do not yield a unique language, identification in the limit is impossible.

- 7.5 Prove that identification in the limit from text is always possible if \(\mathcal{L}\) is a finite set.

- 7.6 Let us say that a learning algorithm \(\mathbf{A}\) is an identification algorithm for a class \(\mathcal{G}(\Sigma)\) iff \(\mathcal{A}\) identifies \(\mathcal{G}(\Sigma)\) in the limit. Let us now consider the set \(\mathcal{A}(\mathcal{G}(\Sigma))\) of all identification algorithms for a class \(\mathcal{G}(\Sigma)\). A **universal characteristic sample** for \(\mathcal{A}(\mathcal{G}(\Sigma))\) is a sample \(U_{CS}\) such that \(\forall \mathbf{A} \in \mathcal{A}(\mathcal{G}(\Sigma)), \forall \mathcal{G} \in \mathcal{G}, \forall \Phi \in \text{Pres}(L(\mathcal{G})), \forall n \in \mathbb{N} : U_{CS} \subseteq \phi_n \Longrightarrow \mathbb{L}(\mathbf{A}(\phi_n)) = L(\mathcal{G})\). Prove that in the case where \(\mathcal{G}\) is the class of DFAs there is no finite universal characteristic sample.

- 7.7 Suppose we used the following definition of characteristic samples for learning from text:

**Definition 7.7.1 (Polynomial characteristic sample (2))** A class \(\mathcal{G}\) admits **polynomial characteristic samples** iff there exists an algorithm \(\mathbf{A}\) and a polynomial \(p()\) such that \(\forall \mathcal{G} \in \mathcal{G}, \forall \text{CS} \subseteq \mathbf{X} \forall \Phi \in \text{Pres}(L(\mathcal{G})), \forall n \in \mathbb{N} : (|\text{CS}| \le p(||\mathcal{G}||) \land \text{CS} \subseteq \phi_n) \Longrightarrow L(\mathbf{A}(\phi_n)) = L(\mathcal{G})\).

The difference between this definition and Definition 7.3.3 (page 154) relies on the fact that the size of the sample is no longer counted as the number of strings it contains: the length of these strings is no longer an issue. Prove (by producing a convenient, albeit artificial) class, that this definition is weaker than Definition 7.3.3.

- 7.8 Propose a randomised algorithm to learn \(\text{CONE}(\Sigma)\). Prove that this algorithm, given any presentation, has a convergence point.

- 7.9 Prove that if an algorithm does not have a convergence point for some presentation, it does not identify it in the limit. What do you think of this definition?

- 7.10 Prove that \(\text{BALE}(\Sigma)\) (Section 3.6.1, page 65) is not identifiable in the IPE, MC and CS settings.

- 7.11 Prove that GB(Σ) (Section 3.6.1, page 65) is identifiable in the IPE, MC and CS settings.

- 7.12 Prove that CONE(Σ) (Section 3.6.2, page 65) is identifiable in the IPE, MC and CS settings.

- 7.13 Prove that CONONE(Σ) (Section 3.6.3, page 65) is identifiable in the IPE, MC and CS settings.

- 7.14 Prove that if we restrict only to conservative and consistent learning algorithms, then the IPE and MC classes coincide.

- 7.15 There are various definitions of incremental identification. This is one:

> **Definition 7.7.2** An algorithm **A incrementally** identifies grammar class **G** in the limit iff given any **T** in **G**, and any presentation **φ** of **L(T)**, there is a rank **n** such that if **i ≥ n**, **A(φ(i), G_i) ≡ T**.

Prove that **DFA(Σ)** are not incrementally identifiable in the limit.

- 7.16 Using Definition 7.7.2, find a (simple) class that is incrementally identifiable in the limit.

- 7.17 Let us call a presentation **infinitely redundant** iff every element appears infinitely often. For example an infinitely redundant text presentation is a **φ** for **L**, such that given any **w** in **L**, the number of **i ∈ N** for which **φ(i) = w** is infinite. How can incremental learning of balls of strings now become possible?

- 7.18 Adapt Definition 7.7.2 to the case of learning with a fixed (instead of one) number of examples in memory.

## 7.8 Conclusions of the chapter and further reading

### 7.8.1 Bibliographical background

The introduction of this chapter (Section 7.1) is built from different surveys of the literature and most specifically those by Yasubumi Sakakibara (Sakakibara, 1997) and Colin de la Higuera (de la Higuera, 2005). Alternatively a presentation of the field for theoreticians can be found in (Fernau & de la Higuera, 2004) whereas a presentation for linguists is (Adriaans & van Zaanen, 2004). Satoshi Kobayashi also discusses these questions in (Kobayashi, 2003).

Between the elements we used to back up the point about why theory should be preferred, we mentioned the fact that grammatical inference competitions had provided evidence to this respect. The best known competitions are: the ABBADINGO competition (Lang & Pearlmutter, 1997), the GOWACHIN challenge (Lang, Pearlmutter & Coste, 1998), the OMPHALOS competition (Starkie, Coste & van Zaanen, 2004b) and the TENJINNO competition (Clark, 2006, Starkie, van Zaanen & Estival, 2006). A competition involving noisy data also was organised inside the community working on genetic algorithms (Lucas, 2004).
