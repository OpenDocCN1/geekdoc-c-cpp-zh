**Theorem 2.3.7.** Let \(A\) be a dyadic figure. If \(v \in \operatorname{Adm}(A;\mathbb{R}^n)\) is such that \(\operatorname{div} v\) belongs to \(L^1(A)\), then

\[\int_A \operatorname{div} v\, d\mathcal{L}^n = \int_{\partial A} v\cdot \nu_A\, d\mathcal{H}^{n-1}.\]

Proof. Defining \(f\) as in Lemma 2.3.6, we have \(f\in L^1(A)\) and

\[\int_A f\, d\mathcal{L}^n = \int_A \operatorname{div} v\, d\mathcal{L}^n.\]

Choose \(\varepsilon>0\), and select a function \(\delta:A\to\mathbb{R}_+\) associated with \(\varepsilon\) and \(f\) according to Henstock's lemma. By Lemma 2.3.6, there is a \(\delta\)-fine partition \(P:=\{(C_1,x_1),\ldots,(C_p,x_p)\}\) such that \([P]=A\) and

\[\left|\int_A \operatorname{div} v\, d\mathcal{L}^n - \int_{\partial A} v\cdot \nu_A\, d\mathcal{H}^{n-1}\right| \le \left|\int_A f\, d\mathcal{L}^n - \sum_{i=1}^p f(x_i)|C_i|\right| + \left|\sum_{i=1}^p f(x_i)|C_i| - \int_{\partial A} v\cdot \nu_A\, d\mathcal{H}^{n-1}\right| < 2\varepsilon. \quad \square\]

**Remark 2.3.8.** Some comments are in order.

+   (1) The assumptions of Theorem 2.3.7 are met if \(v\in \operatorname{Lip}(A;\mathbb{R}^n)\), since \(\|\operatorname{div} v\|_{L^\infty(A)}\le n\operatorname{Lip} v\).

+   (2) Let \(v(0):=0\), and \(v(x):=x\cos|x|^{-n-1}\) for \(x\in\mathbb{R}^n-\{0\}\). Then \(v\in \operatorname{Adm}(\mathbb{R}^n;\mathbb{R}^n)\), but \(\operatorname{div} v\) does not belong to \(L^1(A)\) if \(A\) is a figure containing 0. Still, the flux of \(v\) can be calculated from \(\operatorname{div} v\) by an averaging process which extends the Lebesgue integral. For a deeper analysis of this phenomenon, we refer the interested reader to [49, 51]; also see Chapter 9 below.

+   (3) Assume \(n=1\), and let \(v:\mathbb{R}\to\mathbb{R}\) be differentiable almost everywhere and such that
+   \[\int_a^b v'\, d\mathcal{L}^1 = v(b)-v(a)\]
+   for each dyadic cell \([a,b]\subset\mathbb{R}\). Since [29, Section 2.4.3] implies
+   \[\mathcal{H}^s\left(\{x\in\mathbb{R}: H_s v(x)>0\}\right)=0\]
+   for each \(0\le s<1\), condition (ii) of Definition 2.3.1 cannot be omitted. The Cantor-Vitali function (Example 9.2.5 below) and its multidimensional analogue [54] provide another rationale for the definition of admissible vector fields.

+   (4) It is clear that using essentially the same arguments, the divergence theorem can be established for arbitrary figures. We employed dyadic figures merely for convenience. Theorem 2.3.7 is only a preliminary