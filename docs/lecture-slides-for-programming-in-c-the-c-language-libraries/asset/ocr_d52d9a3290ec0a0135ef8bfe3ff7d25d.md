# Solving Recurrence Relations

+   no known general technique for solving recurrence relations

+   solving recurrence relations somewhat of an art

+   linear constant coefficient difference equations can be solved using z transform

+   Master theorem can be used to solve some recurrence relations of form:
+   \( f(n) = g(n) + af(n/b) \)

+   Akra-Bazzi theorem can be used to solve some recurrence relations of form:
+   \( f(n) = g(n) + \sum_{i=0}^{L-1} a_i f(b_i n + h_i(n)) \)

+   need to be careful about non-integer sequence indices arising in recurrence relations like:
+   \( T(n) = \sum_{i=0}^{L-1} a_i T(n/b_i) + f(n) \)

+   preceding formula does not make sense if \( n/b_i \) is not integer

+   in many cases, if this issue ignored, correct asymptotic bound still obtained, although without being correctly justified

+   numerous software tools available for solving recurrence relations, such as WolframAlpha and PURRS