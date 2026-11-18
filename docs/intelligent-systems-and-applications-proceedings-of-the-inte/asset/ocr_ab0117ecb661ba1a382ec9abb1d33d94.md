# ## 6 Conclusion

In this paper, we have proposed a pre-filtering scheme to reduce the false positive rate of a bloom filter. The proposed pre-filtering scheme works by creating a filter to stand for how a pattern set distributes over its universe roughly, so that it can filter out lots of input that does not concern the membership and hence the false positives can be reduced significantly. We have validated our idea in regard to false positive rates through analysis and experiments, and also compare the results to standard bloom filters, bloom filters with the power of two choices and the partitioned hashing approach. Through the results we have shown that our pre-filtered bloom filter outperforms the others in most of the cases.

For future work, as we have mentioned in Section 4, the distribution of a pattern set in its universe should be considered thoroughly when designing a pre-filtering scheme. So, we suggest that this could be a direction to work on in the future. Additionally, according to our studies, lots of applications that use bloom filters as core components have a severe need in throughputs. This motivates us to continue our work on parallelizing the implementation of the pre-filtered bloom filter and try to optimize the throughput.

# ## References

+   1. Burton H. Bloom. Space/time trade-offs in hash coding with allowable errors. *Commun. ACM*, 13(7):422–426, 1970.
+   2. Andrei Z. Broder and Michael Mitzenmacher. Survey: Network applications of Bloom filters: A survey. *Internet Mathematics*, 2004.
+   3. Sarang Dharmapurikar, Praveen Krishnamurthy, and David E. Taylor. Longest prefix matching using bloom filters. In *SIGCOMM ’03: Proceedings of the 2003 conference on Applications, technologies, architectures, and protocols for computer communications*, pages 201–212, New York, NY, USA, 2003. ACM.
+   4. Sarang Dharmapurikar, Praveen Krishnamurthy, Todd S. Sproull, and John W. Lockwood. Deep Packet Inspection using Parallel Bloom Filters. *IEEE Micro*, 24(1):52–61, 2004.
+   5. Ozgur Erdogdu and Pei Cao. Hash-va: fast virus signature scanning by cache-resident filters. In *GLOBECOM*, page 6. IEEE, 2005.
+   6. Iulian Moraru and David G. Andersen. Exact pattern matching with feed-forward bloom filters. *ACM Journal of Experimental Algorithmics*, 17(1), 2011.
+   7. Gahyun Park and Minseok Kwon. An enhanced bloom filter for longest prefix matching. In *IWQoS*, pages 157–162. IEEE, 2013.
+   8. M. V. Ramakrishna. Practical performance of bloom filters and parallel free-text searching. *Commun. ACM*, 32(10):1237–1239, 1989.
+   9. Adam Kirsch and Michael Mitzenmacher. Building a better bloom filter. Technical report, Harvard University Computer Science Technical Report TR-02-05, 2005.
+   10. Peter C. Dillinger and Panagiotis Manolios. Bloom filters in probabilistic verification. In *FMCAD*, pages 367–381, 2004.
+   11. Peter C. Dillinger and Panagiotis Manolios. Fast and accurate bitstate verification for spin. In Susanne Graf and Laurent Mounier, editors, *SPIN*, volume 2989 of *Lecture Notes in Computer Science*, pages 57–75. Springer, 2004.