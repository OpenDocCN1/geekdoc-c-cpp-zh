![](bbox=[0.15, 0.08, 0.85, 0.39])

Fig. 15.4. 1-contexts.

+   - 1-contexts(N3)={(?b b $ a)} (1-context (b))
+   - 1-contexts(N4)={(?b?b ?(a b)a)}$ (1-context (d))
+   - 1-contexts(N5)={(?$ a)} (1-context (c))
+   - 1-contexts(N6)={(?a b $ S)} (1-context (a))
+   - 1-contexts(N7)={(?b b $ a)} (1-context (b))
+   - 1-contexts(N8)={(?$ (b a))} (1-context (e))
+   - 1-contexts(N9)={(?b?a S)} (1-context (f))

Now suppose we are running Algorithm 15.2 with k = 1.

+   - The initial grammar is
+   
+     N1 -> N2 N4 + Nsa + baN6 + bbN7a + N8gN9; N2 -> bbN3a; N3 -> ab; N4 -> ba;
+     N5 -> ab; N6 -> ab; N7 -> ab; N8 -> ba; N9 -> ba.
+   - Since we have the rules N3 -> ab and N7 -> ab, ba, N3 and N7 share a common 1-context, the grammar is not reset-free, so N3 and N7 are merged (into N3). At this point our running grammar is
+   
+     N1 -> N2 N4 + Nsa + baN6 + bbN3a + N8gN9; N2 -> bbN3a; N3 -> ab; N4 -> ba;
+     N5 -> ab; N6 -> ab; N8 -> ba; N9 -> ba.
+   - The algorithm then discovers that for N1 and N2 the invertibility condition doesn't hold, so they are merged, resulting in the grammar
+   
+     N1 -> N1 N4 + N5a + baN6 + bbN3a + N8gN9; N3 -> ab; N4 -> ba; N5 -> ab; N6 -> ab;
+     N8 -> ba; N9 -> ba.
+   - At this point the algorithm halts. One can notice that the grammar can be simplified without modifying the language.