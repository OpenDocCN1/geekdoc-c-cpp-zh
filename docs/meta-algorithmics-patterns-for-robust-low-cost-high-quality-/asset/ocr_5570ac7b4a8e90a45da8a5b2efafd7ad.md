In order to address this potential risk to privacy, one approach is to anonymize the browsing experience of the user. For simplicity, suppose that all web browsing consists of just six classes of information, as given in this set: [entertainment, news, on-line shopping, sports, travel, weather], abbreviated [E, N, O, S, T, W]. We represent the relative browsing behavior of the user as

```
[p(E), p(N), p(O), p(S), p(T), p(W)],
```

where p(E) + p(N) + p(O) + p(S) + p(T) + p(W) = 1.0 represents the user’s _actual on-line interaction_ (AOI). Suppose the following “mean,” or μ, user is profiled, which represents the average behavior of a large set (e.g., “training set”) of users:

```
[p_u(E) = 0.1, p_u(N) = 0.3, p_u(O) = 0.25, p_u(S) = 0.1, p_u(T) = 0.05, p_u(W) = 0.2].
```

Now suppose we have two different users, A and B. User A browses primarily to shop on-line and read entertainment news, so User A has the profile:

```
[p_A(E) = 0.4, p_A(N) = 0.1, p_A(O) = 0.4, p_A(S) = 0.0, p_A(T) = 0.0, p_A(W) = 0.1].
```

User B, on the other hand, prefers news, sports, and travel, and so has the profile:

```
[p_B(E) = 0.0, p_B(N) = 0.35, p_B(O) = 0.05, p_B(S) = 0.3, p_B(T) = 0.2, p_B(W) = 0.1].
```

In order to anonymize each user, we need to add the appropriate amount of _obfuscating on-line interaction_ (OOI) for each. To do this, we rewrite the user profiles as ratios of the on-line browsing profiles for the mean user. Thus, for User A, the new ratio-based profile (RBP) becomes:

```
[p_A(E)/p_u(E), p_A(N)/p_u(N), p_A(O)/p_u(O), p_A(S)/p_u(S), p_A(T)/p_u(T), p_A(W)/p_u(W)].
```

The relative amount of OOI to add, R = (OOI/AOI), is given by

```
R = \frac{OOI}{AOI} = \max \left( \frac{p_A(*)}{p_u(*)} \right) - 1.0 .
```

For the User A above, the RBP is [4.0, 0.333, 1.6, 0.0, 0.0, 0.5], and so R = 4.0 - 1.0 = 3.0. We therefore need to add three times as much OOI as AOI itself. This additional content must contain no information from the highest ratio class in the RBP:

```
RBP[] = [p_A(E)/p_u(E), ..., p_A(W)/p_u(W)].
```

The OOI values are readily obtained using the following equation:

```
OOI_A(*) = r_{max} p_u(*) - p_A(*) ,
```