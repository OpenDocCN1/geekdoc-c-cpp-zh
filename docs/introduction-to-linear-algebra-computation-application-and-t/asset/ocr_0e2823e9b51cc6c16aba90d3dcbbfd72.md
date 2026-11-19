+   2. For all u, v, w \in R^n, (u + v) + w = u + (v + w).
+   3. There exists 0 \in R^n, such that for all u \in R^n, u + 0 = u.
+   4. For each u \in R^n, there is a v \in R^n such that u + v = 0.
+   5. For all u, v \in R^n, and a \in R, a(u + v) = au + av.
+   6. For all u \in R^n, and a, b \in R, (a + b)u = au + bu.
+   7. For all u \in R^n, and a, b \in R, (ab)u = a(bu).
+   8. For all u \in R^n, 1u = u.

Proof 1.1 We shall prove some of the properties and leave the rest to the reader. Property 0 is clear from the properties of real numbers, since adding or multiplying real numbers yields another real number. For Property 1, let u = [a_1, ..., a_n] and v = [b_1, ..., b_n]. Then by properties of real numbers,

```
u + v = [a_1, ..., a_n] + [b_1, ..., b_n] = [a_1 + b_1, ..., a_n + b_n]
= [b_1 + a_1, ..., b_n + a_n] = [a_1, ..., a_n] + [b_1, ..., b_n] = v + u.
```

To verify Property 3, the 0 we are looking for is [0, ..., 0]. To verify Property 7, notice that

```
(ab)u = (ab)[a_1, ..., a_n] = [(ab)a_1, ..., (ab)a_n] = [a(ba_1), ..., a(ba_n)] =
a[ba_1, ..., ba_n] = a(b[a_1, ..., a_n]) = a(bu).
```

Some remarks are in order here before we continue. The reader may not realize or perhaps find it confusing that we have named two different objects with the name 0 and two different operations by the name + (in both R and R^n). But there is really no possibility of misunderstanding. For when one sees, for instance, the statement a + 0, we know from the context that both 0 and + refer to scalar arithmetic in R versus u + 0 which must by the context refer to vector arithmetic in R^n.

The set of vectors e_1 = [1, 0, ..., 0], e_2 = [0, 1, ..., 0], ..., e_n = [0, 0, ..., 1] are called the **standard basis** vectors and play a special role in linear algebra.

For n = 2 and n = 3, the notation is conventionally different: For n = 2 and n = 3,

```
i = [1, 0] and j = [0, 1].
```

```
i = [1, 0, 0], j = [0, 1, 0] and k = [0, 0, 1].
```