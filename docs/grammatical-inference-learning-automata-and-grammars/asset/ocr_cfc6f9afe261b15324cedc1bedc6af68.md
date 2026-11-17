![](bbox=[0.23, 0.08, 0.77, 0.31])

Fig. 4.6. A 2-edge DFA.

A string \(x = c_1 \cdots c_{|x|}\) belongs to \(\mathbb{L}(\mathcal{A})\) if there is a sequence of states \(q_{i_0} q_{i_1} \cdots q_{i_{|x|}}\) with \(\delta(q_{i_j}, a_j, b_j) = q_{i_{j+1}}\) and \(a_j \le c_j \le b_j\). And of course \(q_{i_{|x|}}\) has to be a final accepting state.

The extension of \(\delta\) is done as usual and the language recognised by \(\mathcal{A}\), \(\mathbb{L}(\mathcal{A})\), is \(\{a \in \Sigma^* : \delta(q_i, w) \in \mathbb{F}_{\mathcal{A}}^2\}\).

**Example 4.4.2** We represent in Figure 4.6 a 2-edge automaton. Notice that the same language can also be represented by a 3-edge automaton, but not by a 1-edge automaton. Here, \(102 \in \mathbb{L}(\mathcal{A})\).

Clearly any \(k\)-edge DFA is also a DFA but the converse is not true. Moreover if \(k\) is fixed, one can easily build (for an alphabet of size more than \(k\)) a regular language that cannot be represented by a \(k\)-edge DFA. Also it should be pointed out that the case where \(k\) is the size of the alphabet is of no new interest at all, as it corresponds to a normal DFA.

There are then a number of possible problems concerning these automata: to decide if a given sample allows at least one \(k\)-edge DFA consistent with it, to find some pumping lemma or to study the closure properties. These characterisations would possibly allow learning algorithms to be designed in the setting where the alphabets are huge but structured.