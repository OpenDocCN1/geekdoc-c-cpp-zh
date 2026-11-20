# sum of functions:

+   - if \( f_1 \in \Theta(g) \) and \( f_2 \in \Theta(g) \), then \( f_1 + f_2 \in \Theta(g) \)
+   - if \( f_1 \in O(g) \) and \( f_2 \in O(g) \), then \( f_1 + f_2 \in O(g) \)
+   - if \( f_1 \in \Omega(g) \) and \( f_2 \in \Omega(g) \), then \( f_1 + f_2 \in \Omega(g) \)

# multiplication by constant:

+   - for all positive functions \( f \) and all positive constants \( a \), \( af \in \Theta(f) \), \( af \in O(f) \), and \( af \in \Omega(f) \)

# product of functions:

+   - for all positive functions \( f_1, f_2, g_1, g_2 \), if \( f_1 \in \Theta(g_1) \) and \( f_2 \in \Theta(g_2) \), then \( f_1 f_2 \in \Theta(g_1 g_2) \)
+   - for all positive functions \( f_1, f_2, g_1, g_2 \), if \( f_1 \in O(g_1) \) and \( f_2 \in O(g_2) \), then \( f_1 f_2 \in O(g_1 g_2) \)
+   - for all positive functions \( f_1, f_2, g_1, g_2 \), if \( f_1 \in \Omega(g_1) \) and \( f_2 \in \Omega(g_2) \), then \( f_1 f_2 \in \Omega(g_1 g_2) \)

# examples:

+   - if \( f \in \Theta(n) \), then \( nf(n) \in \Theta(n^2) \)
+   - if \( f \) and \( g \) are positive functions in \( \Theta(1) \), then \( f + g \in \Theta(1) \)