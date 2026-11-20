\(\Pr(w \notin S' | w \in S) = \Pr(H(w) \notin S \mid w \in S)\)

Since throw out lower Degree endpoint

\(\le \sum_{z \in H(w)} \Pr(z \in S | w \in S)\) by union bound

\(\cancel{\sum} \sum_{z \in H(w)} \frac{\Pr(z \in S, w \in S)}{\Pr(w \in S)}\)

\(= \sum_{z \in H(w)} \frac{\Pr(z \in S) \Pr(w \in S)}{\Pr(w \in S)}\) Using Pairwise Independence

\(= \sum_{z \in H(w)} \Pr(z \in S)\)

\(= \sum_{z \in H(w)} \frac{1}{2d_G(z)}\)

\(\le \sum_{z \in H(w)} \frac{1}{2d_G(w)}\)

\(\le \frac{1}{2}\)