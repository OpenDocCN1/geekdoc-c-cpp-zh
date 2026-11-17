far from the ideal solution we should accept to be. Obviously the smaller this parameter, the more examples and time the learner should be allowed in order to meet the bound. Typically, these resources will be functions of \(\frac{1}{\epsilon}\). On the other hand one can never be sure that the sampling process is significant. Obviously we will only sample a finite number of times, and therefore, we can expect to be unlucky from time to time. This is taken into account by the confidence parameter \(\delta\). Inside \(\delta\) we will put the probability that sampling has gone wrong. Again, the smaller the \(\delta\), the more resources the learner will need.

# 10.1 About sampling

The first problem about sampling is that it may not be that easy to do! There are many situations where there is a distribution over the strings, but just ‘picking a string’ is not that easy. Let us suppose nevertheless for the moment that this is not the case and that we are in a context where sampling is possible.

From a theoretical point of view let us imagine we are sampling by using a PFA. This defines a distribution over strings so it seems that it would be easy to use the PFA. But, unless the underlying language is finite, the generation process only terminates with probability one! Indeed, since a string is generated character by character, there is a loop in the PFA (if the underlying language is infinite) and therefore the probability of adding another character is not null. Indeed, the probability of generating an infinitely long string is zero, but the problem remains.

We will therefore have to make a distinction between learning using probabilistic queries (such as EX) and learning using exact queries (for instance if we interrogate the Oracle and ask for the probability of a given string).

In the case of learning from strings, when sampling, we have to deal with several different issues: the cost, the distribution and being able to specialize the queries.

Even if in practice, sampling may have a cost, we will consider that sampling is done through using a very simple query EX(), which returns in O(1) a string, with its label; the length of this string therefore only intervenes when we read it. Again, by doing this we are not addressing the difficult question of the generating process terminating only with probability one. The position we choose is more practical than theoretical.

If we have access to different distributions, we will indicate which one we use when sampling as follows: EX\(_\mathcal{D}\)() gets a new example using the distribution \(\mathcal{D}\).

We are going to sample examples which will be used to learn from. In the case of strings, there is always the risk (albeit often small) of sampling a string too long to account for in polynomial time. In order to deal with this problem, we can sample from a distribution restricted to strings shorter than a specific value given by the following lemma:

**Lemma 10.1.1** _Let_ \(\mathcal{D}\) _be a distribution over_ \(\Sigma^*\)_. Then given any_ \(\epsilon > 0\) _and any_ \(\delta > 0\)_, with probability at least_ \(1 - \delta\) _we have: if we draw, following distribution_ \(\mathcal{D}\)_, a sample S of size_ \(|S|\) _at least_ \(\frac{1}{\epsilon} \ln \frac{1}{\delta}\)_, the probability that a new string x is longer than any string seen in the sample is less than_ \(\epsilon\)_. Formally, if we write_ \(\mu_S = \max\{|y| : y \in S\}\)_, then_ \(\text{\textit{Pr}}_\mathcal{D}(|x| > \mu_S) < \epsilon\) _._