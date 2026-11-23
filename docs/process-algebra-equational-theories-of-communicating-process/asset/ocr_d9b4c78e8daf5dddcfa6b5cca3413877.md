(ii) Assume \( p \equiv a(q, r) \), for some \( q, r \in \mathcal{C}(\Sigma_1) \). Let \( q_1, r_1 \in \mathcal{B}(\Sigma_1) \) be basic terms such that \( T_1 \vdash q = q_1 \) and \( T_1 \vdash r = r_1 \); furthermore, based on (2.2.1), assume that \( m, n \in \mathbf{N} \) are natural numbers such that \( q_1 = s^m(0) \) and \( r_1 = s^n(0) \). Using (2.2.2) of Example 2.2.11, it follows that \( T_1 \vdash p = a(q, r) = a(s^m(0), s^n(0)) = s^{m+n}(0) \), which is a basic \( \Sigma_1 \)-term.

(iii) Assume \( p \equiv m(q, r) \), for some \( q, r \in \mathcal{C}(\Sigma_1) \). Let \( q_1, r_1 \in \mathcal{B}(\Sigma_1) \) be basic terms such that \( T_1 \vdash q = q_1 \) and \( T_1 \vdash r = r_1 \); assume that \( m, n \in \mathbf{N} \) are natural numbers such that \( q_1 = s^m(0) \) and \( r_1 = s^n(0) \). Using (2.2.3), it follows that \( T_1 \vdash p = m(q, r) = m(s^m(0), s^n(0)) = s^{mn}(0) \).

Based on Definition 2.2.12, it is now valid to conclude that property (2.2.4) is true for all closed \( \Sigma_1 \)-terms.

It is often necessary or useful to extend an equational theory with additional constant and/or function symbols and/or axioms.

**Definition 2.2.14 (Extension of an equational theory)** Consider two equational theories \( T_1 = (\Sigma_1, E_1) \) and \( T_2 = (\Sigma_2, E_2) \). Theory \( T_2 \) is an *extension* of theory \( T_1 \) if and only if \( \Sigma_2 \) contains \( \Sigma_1 \) and \( E_2 \) contains \( E_1 \).

**Example 2.2.15 (Extension of an equational theory)** Table 2.2 describes the extension of equational theory \( T_1 \) of Example 2.2.5 with an extra binary function symbol e. The first entry of Table 2.2 simply says that theory \( T_2 \) extends theory \( T_1 \). The other two entries of Table 2.2 list the *new* constant and function symbols in the signature of the extended theory, one symbol in this particular example, and the new axioms.

| | |
|---|---|
| T2 | |
| T1: | |
| binary: e; | |
| x, y: | |
| e(x, 0) = s(0) | PA5 |
| e(x, s(y)) = m(e(x, y), x) | PA6 |

Table 2.2. The equational theory \( T_2 = (\Sigma_2, E_2) \).

It is often desirable that an extension of an equational theory such as the one of Example 2.2.15 satisfies the property that it does not influence what