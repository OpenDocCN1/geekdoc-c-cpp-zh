Set \( W_0^k = D_0^k = 0 \) and let
\( TS_n^k = \sum_{i=1}^n S_i^k; TS_0^k = 0, n = 1, 2, ..., k = 1, 2, ..., K, \)
\( TT_n = \sum_{i=1}^n T_i; TT_0 = 0, n = 1, 2, ..., k = 1, 2, ..., K, \)
\( B_n^k = TS_n^k - TT_n, n = 1, 2, ..., k = 1, 2, ..., K, \)
\( TW_n^k = \sum_{i=1}^n W_i^k; TW_0^k = 0, n = 1, 2, ..., k = 1, 2, ..., K, \) and
\( TD_n^k = \sum_{i=1}^n D_i^k; TD_0^k = 0, n = 1, 2, ..., k = 1, 2, ..., K. \)

In these definitions, \( TS_n^k \) is the sum of the first \( n \) service times at switch \( k \), \( TT_n \) is the sum of the first \( n \) inter-arrival times to the first switch, \( TW_n^k \) is the total time spent by the \( n \)th packet at the first \( k \) switches, and \( TD_n^k \) is the total delay experienced by the \( n \)th packet at the first \( k \) switches. We are interested in \( TD_n^K \), the total mean delay in queue in the system. It is shown by Harrison\(^\text{24}\) that

\( TW_n^k = \max_{0 \le t_0 \le t_1 \le ... \le t_n = n} [(B_{t_n}^k - B_{t_{n-1}}^k) + (B_{t_{n-1}}^{k-1} - B_{t_{n-2}}^{k-1}) + ... + (B_{t_1}^1 - B_{t_0}^1)] + S_n^k \) (1)

Further, if the utilization of the switches are strictly less than one, then as \( n \to \infty \), the random vector \( (TW_n^1, TW_n^2, ..., TW_n^K) \) converges in distribution to a non-defective random vector (see Theorem 1, Harrison\(^\text{24}\)) We now address the upper bound on the total delay in the tandem system. The relation in (1) can be rewritten as

\( D_{n+1}^k = \max_{t_{n-1} \le t \le n} [TW_{t-1}^{k-1} - TW_{t-1}^k + B_n^k - B_{t-1}^k] \)
\( = (D_n^k + S_n^k - (TW_{n+1}^{k-1} + T_n - TW_n^{k-1}))^+, \) (2)

where \( \left(TW_{n+1}^{k-1} + T_n - TW_n^{k-1}\right) \) is the inter-arrival time between the \( n \)th and the \( (n+1) \)st packets to the \( k \)th switch (to see this, set time to be zero when the \( n \)th packet arrives, then the \( n \)th packet reaches switch \( k \) at time \( TW_n^{k-1} \), and the \( (n+1) \)st packet reaches switch \( k \) at time \( TW_{n+1}^{k-1} + T_n \)). Rewritten in this form, equation (2) is the standard Lindley recursion for the delay in a single-server queue (for example, see Wolff\(^\text{41}\)). The \( (n+1) \)st packet has to wait for a time at least equal to \( (TW_{n+1}^k - T_n) \), i.e., the total time spent by the \( n \)th packet at the first \( (k-1) \) switches less the inter-arrival time between the \( n \)th and the \( (n+1) \)st packet, before being served at the \( (k-1) \)st switch. The