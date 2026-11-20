# Preliminaries: The Data Stream Model

# 0.1 The Basic Setup

In this course, we are concerned with algorithms that compute some function of a massively long input stream \(\sigma\). In the most basic model (which we shall call *vanilla streaming model*), this is formalized as a sequence \(\sigma = (a_1, a_2, \dots, a_m)\), where the elements of the sequence (called *tokens*) are drawn from the universe \([n] := \{1, 2, \dots, n\}\). Note the two important size parameters: the stream length, \(m\), and the universe size, \(n\). If you read the literature in the area, you will notice that some authors interchange these two symbols. In this course, we shall consistently use \(m\) and \(n\) as we have just defined them.

Our central goal will be to process the input stream using a small amount of *space* \(s\), i.e., to use \(s\) bits of random-access working memory. Since \(m\) and \(n\) are to be thought of as "huge," we want to make \(s\) much smaller than these; specifically, we want \(s\) to be *sublinear* in both \(m\) and \(n\). In symbols, we want

\(s = o(\min\{m, n\}) . \quad (1)\)

The holy grail is to achieve

\(s = O(\log m + \log n) , \quad (2)\)

because this amount of space is what we need to store a constant number of tokens from the stream and a constant number of counters that can count up to the length of the stream. Sometimes we can only come close and achieve a space bound of the form \(s = \text{polylog}(\min\{m,n\})\), where \(f(n) = \text{polylog}(g(n))\) means that there exists a constant \(c > 0\) such that \(f(n) = O((\log g(n))^c)\).

The reason for calling the input a stream is that we are only allowed to access the input in "streaming fashion." That is, we do not have random access to the tokens and we can only scan the sequence in the given order. We do consider algorithms that make \(p\) passes over the stream, for some "small" integer \(p\), keeping in mind that the holy grail is to achieve \(p = 1\). As we shall see, in our first few algorithms, we will be able to do quite a bit in just one pass.

# 0.2 The Quality of an Algorithm's Answer

The function we wish to compute—\(\phi(\sigma)\)—say is often real-valued. We shall typically seek to compute only an *estimate* or approximation of the true value of \(\phi(\sigma)\), because many basic functions can provably not be computed exactly using sublinear space. For the same reason, we shall often allow *randomized* algorithms that may err with some small, but controllable, probability. This motivates the following basic definition.

**Definition 0.2.1.** Let \(\mathscr{A}(\sigma)\) denote the output of a randomized streaming algorithm \(\mathscr{A}\) on input \(\sigma\); note that this is a random variable. Let \(\phi\) be the function that \(\mathscr{A}\) is supposed to compute. We say that the algorithm \((\varepsilon, \delta)\)-estimates \(\phi\) if